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
}

local currentTrack = nil
local currentEmoteName = nil
local moveConn = nil

local function getRigParts()
	local char = player.Character
	if not char then
		return nil, nil
	end
	local hum = char:FindFirstChildOfClass("Humanoid")
	local anim = hum and (hum:FindFirstChildOfClass("Animator") or Instance.new("Animator", hum))
	return hum, anim
end

local function stopCurrentEmote()
	if moveConn then
		moveConn:Disconnect()
		moveConn = nil
	end
	if currentTrack then
		pcall(function()
			currentTrack:Stop()
			currentTrack:Destroy()
		end)
		currentTrack = nil
	end
	currentEmoteName = nil
end

local function playEmoteByName(emoteName)
	local rawId = EmoteList[emoteName]
	if not rawId then
		return
	end

	local humanoid, animator = getRigParts()
	if not humanoid or not animator then
		return
	end

	if humanoid.RigType ~= Enum.HumanoidRigType.R6 then
		warn("ตัวละครปัจจุบันไม่ใช่ R6")
		return
	end

	local formattedId = string.match(rawId, "^rbxassetid://") and rawId or ("rbxassetid://" .. rawId)
	stopCurrentEmote()

	local anim = Instance.new("Animation")
	anim.AnimationId = formattedId

	local ok, track = pcall(function()
		return animator:LoadAnimation(anim)
	end)
	if not ok or not track then
		warn("โหลดแอนิเมชันไม่สำเร็จ: " .. tostring(track))
		return
	end

	track.Looped = emoteConfig.Looped
	track.Priority = Enum.AnimationPriority.Action
	track:Play()
	track:AdjustSpeed(emoteConfig.Speed)
	track:AdjustWeight(emoteConfig.Weight)

	currentTrack = track
	currentEmoteName = emoteName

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
	local old = parentGui:FindFirstChild("ZaaR6EmoteUI")
	if old then
		old:Destroy()
	end

	local gui = Instance.new("ScreenGui")
	gui.Name = "ZaaR6EmoteUI"
	gui.ResetOnSpawn = false
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	gui.Parent = parentGui

	local toggleBtn = Instance.new("TextButton")
	toggleBtn.Size = UDim2.new(0, 92, 0, 34)
	toggleBtn.Position = UDim2.new(0, 12, 0.5, -120)
	toggleBtn.Text = "Emotes"
	toggleBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 36)
	toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	toggleBtn.Parent = gui

	local frame = Instance.new("ScrollingFrame")
	frame.Size = UDim2.new(0, 195, 0, 215)
	frame.Position = UDim2.new(0, 12, 0.5, -80)
	frame.Visible = true
	frame.CanvasSize = UDim2.new(0, 0, 0, 0)
	frame.AutomaticCanvasSize = Enum.AutomaticSize.Y
	frame.ScrollBarThickness = 4
	frame.BackgroundColor3 = Color3.fromRGB(20, 20, 24)
	frame.Parent = gui

	local listLayout = Instance.new("UIListLayout")
	listLayout.Padding = UDim.new(0, 6)
	listLayout.Parent = frame

	toggleBtn.MouseButton1Click:Connect(function()
		frame.Visible = not frame.Visible
	end)

	for emoteName in pairs(EmoteList) do
		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(1, -10, 0, 32)
		btn.Text = emoteName
		btn.BackgroundColor3 = Color3.fromRGB(45, 45, 54)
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
