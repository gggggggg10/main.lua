local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

local EmoteList = {
	["Emote 1"] = "134737246939931",
	["Caramelldansen R6"] = "92900132509399",
	["Classic /e dance"] = "97269510001529",
	["e"] = "102625716057964",
	["R6 e"] = "106004883683886",
	["Low Cortisol R6"] = "136905489425359",
}

local emoteConfig = {
	Looped = true,
	Speed = 1.0,
	Weight = 1.0,
	StopWhenMoving = true,
	ForceOverride = true,
}

local currentTrack = nil
local currentEmoteName = nil
local moveConn = nil
local keepAliveConn = nil

local function getRig()
	local char = player.Character
	if not char then
		return nil, nil, nil
	end
	local hum = char:FindFirstChildOfClass("Humanoid")
	if not hum then
		return char, nil, nil
	end
	local anim = hum:FindFirstChildOfClass("Animator")
	if not anim then
		anim = Instance.new("Animator")
		anim.Parent = hum
	end
	return char, hum, anim
end

local function clearLoopConns()
	if moveConn then
		moveConn:Disconnect()
		moveConn = nil
	end
	if keepAliveConn then
		keepAliveConn:Disconnect()
		keepAliveConn = nil
	end
end

local function stopCurrentEmote()
	clearLoopConns()
	if currentTrack then
		pcall(function()
			currentTrack:Stop(0)
			currentTrack:Destroy()
		end)
		currentTrack = nil
	end
	currentEmoteName = nil
end

local function stopOtherTracks(animator, keepTrack)
	for _, t in ipairs(animator:GetPlayingAnimationTracks()) do
		if t ~= keepTrack then
			pcall(function()
				t:Stop(0)
			end)
		end
	end
end

local function playEmoteByName(emoteName)
	local rawId = EmoteList[emoteName]
	if not rawId then
		warn("ไม่พบท่า: " .. tostring(emoteName))
		return
	end

	local _, humanoid, animator = getRig()
	if not humanoid or not animator then
		warn("ยังหา Humanoid หรือ Animator ไม่เจอ")
		return
	end

	if humanoid.RigType ~= Enum.HumanoidRigType.R6 then
		warn("ตัวละครในแมพนี้ไม่ใช่ R6 (RigType = " .. tostring(humanoid.RigType) .. ")")
		return
	end

	stopCurrentEmote()
	stopOtherTracks(animator, nil)

	local formattedId = string.match(rawId, "^rbxassetid://") and rawId or ("rbxassetid://" .. rawId)

	local animObj = Instance.new("Animation")
	animObj.AnimationId = formattedId

	local ok, track = pcall(function()
		return animator:LoadAnimation(animObj)
	end)
	animObj:Destroy()

	if not ok or not track then
		warn("โหลดท่าไม่ติด (ID อาจติดสิทธิ์หรือใช้กับ R6 ไม่ได้): " .. tostring(track))
		return
	end

	track.Priority = Enum.AnimationPriority.Action4
	track.Looped = emoteConfig.Looped
	track:Play(0.05, emoteConfig.Weight, emoteConfig.Speed)

	currentTrack = track
	currentEmoteName = emoteName

	if emoteConfig.ForceOverride then
		keepAliveConn = RunService.Heartbeat:Connect(function()
			if not currentTrack or not currentTrack.IsPlaying then
				return
			end
			for _, t in ipairs(animator:GetPlayingAnimationTracks()) do
				if t ~= currentTrack and t.Priority.Value <= currentTrack.Priority.Value then
					pcall(function()
						t:Stop(0)
					end)
				end
			end
		end)
	end

	if emoteConfig.StopWhenMoving then
		moveConn = RunService.RenderStepped:Connect(function()
			if humanoid.MoveDirection.Magnitude > 0.1 then
				stopCurrentEmote()
			end
		end)
	end
end

local function toggleEmote(emoteName)
	if currentEmoteName == emoteName and currentTrack then
		stopCurrentEmote()
	else
		playEmoteByName(emoteName)
	end
end

local function getGuiParent()
	local ok, cg = pcall(function()
		return game:GetService("CoreGui")
	end)
	if ok and cg then
		local testOk = pcall(function()
			local f = Instance.new("Folder")
			f.Parent = cg
			f:Destroy()
		end)
		if testOk then
			return cg
		end
	end
	return player:WaitForChild("PlayerGui")
end

local function buildUI()
	local parentGui = getGuiParent()
	local old = parentGui:FindFirstChild("ZaaR6EmoteForceUI")
	if old then
		old:Destroy()
	end

	local gui = Instance.new("ScreenGui")
	gui.Name = "ZaaR6EmoteForceUI"
	gui.ResetOnSpawn = false
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	gui.Parent = parentGui

	local toggleBtn = Instance.new("TextButton")
	toggleBtn.Size = UDim2.new(0, 96, 0, 34)
	toggleBtn.Position = UDim2.new(0, 12, 0.5, -120)
	toggleBtn.Text = "Emotes R6"
	toggleBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
	toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	toggleBtn.Parent = gui

	local frame = Instance.new("ScrollingFrame")
	frame.Size = UDim2.new(0, 200, 0, 220)
	frame.Position = UDim2.new(0, 12, 0.5, -80)
	frame.Visible = true
	frame.CanvasSize = UDim2.new(0, 0, 0, 0)
	frame.AutomaticCanvasSize = Enum.AutomaticSize.Y
	frame.ScrollBarThickness = 4
	frame.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
	frame.Parent = gui

	local layout = Instance.new("UIListLayout")
	layout.Padding = UDim.new(0, 6)
	layout.Parent = frame

	toggleBtn.MouseButton1Click:Connect(function()
		frame.Visible = not frame.Visible
	end)

	for emoteName in pairs(EmoteList) do
		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(1, -10, 0, 32)
		btn.Text = emoteName
		btn.BackgroundColor3 = Color3.fromRGB(48, 48, 60)
		btn.TextColor3 = Color3.fromRGB(255, 255, 255)
		btn.Parent = frame

		btn.MouseButton1Click:Connect(function()
			toggleEmote(emoteName)
		end)
	end
end

buildUI()

player.CharacterAdded:Connect(function()
	stopCurrentEmote()
end)
