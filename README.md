local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local animator = humanoid:WaitForChild("Animator")

-- ==========================================
-- รายชื่อท่าเต้น (เพิ่มท่าใหม่ต่อท้ายตรงนี้ได้เลย)
-- รูปแบบ: ["ชื่อท่า"] = "ไอดี",
-- ==========================================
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

local currentTrack: AnimationTrack? = nil
local currentEmoteName: string? = nil
local moveConn: RBXScriptConnection? = nil

local function stopCurrentEmote()
	if moveConn then
		moveConn:Disconnect()
		moveConn = nil
	end
	if currentTrack then
		currentTrack:Stop()
		currentTrack:Destroy()
		currentTrack = nil
	end
	currentEmoteName = nil
end

local function playEmoteByName(emoteName: string)
	local rawId = EmoteList[emoteName]
	if not rawId then
		warn("ไม่พบชื่อท่า: " .. tostring(emoteName))
		return
	end

	if humanoid.RigType ~= Enum.HumanoidRigType.R6 then
		warn("ตัวละครปัจจุบันไม่ได้เป็น R6")
		return
	end

	local formattedId = string.match(rawId, "^rbxassetid://") and rawId or ("rbxassetid://" .. rawId)
	stopCurrentEmote()

	local anim = Instance.new("Animation")
	anim.AnimationId = formattedId

	local track = animator:LoadAnimation(anim)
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

-- กดท่าเดิมซ้ำ = ปิด/หยุดท่า | กดท่าอื่น = สลับไปเล่นท่าใหม่
local function toggleEmote(emoteName: string)
	if currentEmoteName == emoteName and currentTrack then
		stopCurrentEmote()
	else
		playEmoteByName(emoteName)
	end
end

-- เปิด/ปิดหน้าต่าง UI (เปลี่ยนชื่อ Frame ให้ตรงกับ UI ใน ScreenGui)
local function toggleMenu(menuFrame: GuiObject?, forceState: boolean?)
	if not menuFrame then
		return
	end
	if forceState ~= nil then
		menuFrame.Visible = forceState
	else
		menuFrame.Visible = not menuFrame.Visible
	end
end

player.CharacterAdded:Connect(function(newChar)
	stopCurrentEmote()
	character = newChar
	humanoid = character:WaitForChild("Humanoid")
	animator = humanoid:WaitForChild("Animator")
end)

-- ตัวอย่างวิธีผูกกับปุ่มใน UI:
-- openCloseButton.MouseButton1Click:Connect(function()
-- 	toggleMenu(emoteMenuFrame)
-- end)
--
-- danceButton.MouseButton1Click:Connect(function()
-- 	toggleEmote("Low Cortisol R6")
-- end)
