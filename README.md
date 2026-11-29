local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

local emoteConfig = {
	Speed = 1.0,
	StopWhenMoving = true,
}

local activeEmote = nil
local animConn = nil
local elapsed = 0

local function getR6Joints(char)
	local torso = char and char:FindFirstChild("Torso")
	local rootPart = char and char:FindFirstChild("HumanoidRootPart")
	local rootJoint = rootPart and rootPart:FindFirstChild("RootJoint")
	if not torso or not rootJoint then
		return nil
	end

	return {
		RootJoint = rootJoint,
		Neck = torso:FindFirstChild("Neck"),
		LeftShoulder = torso:FindFirstChild("Left Shoulder"),
		RightShoulder = torso:FindFirstChild("Right Shoulder"),
		LeftHip = torso:FindFirstChild("Left Hip"),
		RightHip = torso:FindFirstChild("Right Hip"),
	}
end

local function resetJoints(joints)
	if not joints then
		return
	end
	for _, joint in pairs(joints) do
		if joint and joint:IsA("Motor6D") then
			joint.Transform = CFrame.identity
		end
	end
end

local function stopEmote()
	if animConn then
		animConn:Disconnect()
		animConn = nil
	end
	local char = player.Character
	if char then
		resetJoints(getR6Joints(char))
	end
	activeEmote = nil
	elapsed = 0
end

local function applyPose(joints, emoteName, t)
	local s = math.sin(t)
	local c = math.cos(t)
	local fastS = math.sin(t * 2)

	if emoteName == "Caramelldansen Style" then
		if joints.RootJoint then
			joints.RootJoint.Transform = CFrame.new(0, math.abs(s) * 0.25, 0) * CFrame.Angles(0, c * 0.25, s * 0.12)
		end
		if joints.Neck then
			joints.Neck.Transform = CFrame.Angles(0, -c * 0.25, -s * 0.12)
		end
		if joints.LeftShoulder then
			joints.LeftShoulder.Transform = CFrame.new(0, 0.2, 0) * CFrame.Angles(math.rad(-135), 0, math.rad(-20 + s * 25))
		end
		if joints.RightShoulder then
			joints.RightShoulder.Transform = CFrame.new(0, 0.2, 0) * CFrame.Angles(math.rad(-135), 0, math.rad(20 - s * 25))
		end
		if joints.LeftHip then
			joints.LeftHip.Transform = CFrame.Angles(s * 0.35, 0, math.rad(8))
		end
		if joints.RightHip then
			joints.RightHip.Transform = CFrame.Angles(-s * 0.35, 0, math.rad(-8))
		end

	elseif emoteName == "Classic Dance" then
		if joints.RootJoint then
			joints.RootJoint.Transform = CFrame.new(0, math.abs(fastS) * 0.18, 0) * CFrame.Angles(0, s * 0.35, 0)
		end
		if joints.Neck then
			joints.Neck.Transform = CFrame.Angles(0, -s * 0.35, c * 0.1)
		end
		if joints.LeftShoulder then
			joints.LeftShoulder.Transform = CFrame.Angles(math.rad(-75) + c * 0.45, 0, math.rad(-15))
		end
		if joints.RightShoulder then
			joints.RightShoulder.Transform = CFrame.Angles(math.rad(-75) - c * 0.45, 0, math.rad(15))
		end
		if joints.LeftHip then
			joints.LeftHip.Transform = CFrame.Angles(s * 0.45, 0, 0)
		end
		if joints.RightHip then
			joints.RightHip.Transform = CFrame.Angles(-s * 0.45, 0, 0)
		end

	elseif emoteName == "Bounce Groove" then
		if joints.RootJoint then
			joints.RootJoint.Transform = CFrame.new(0, math.abs(s) * 0.3, 0) * CFrame.Angles(c * 0.1, s * 0.2, 0)
		end
		if joints.Neck then
			joints.Neck.Transform = CFrame.Angles(-c * 0.15, -s * 0.2, s * 0.15)
		end
		if joints.LeftShoulder then
			joints.LeftShoulder.Transform = CFrame.Angles(math.rad(-110) + s * 0.5, 0, math.rad(-25))
		end
		if joints.RightShoulder then
			joints.RightShoulder.Transform = CFrame.Angles(math.rad(-110) - s * 0.5, 0, math.rad(25))
		end
		if joints.LeftHip then
			joints.LeftHip.Transform = CFrame.Angles(-s * 0.3, 0, math.rad(10))
		end
		if joints.RightHip then
			joints.RightHip.Transform = CFrame.Angles(s * 0.3, 0, math.rad(-10))
		end
	end
end

local function toggleJointEmote(emoteName)
	if activeEmote == emoteName then
		stopEmote()
		return
	end

	stopEmote()

	local char = player.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not char or not hum then
		warn("ไม่พบ Character หรือ Humanoid")
		return
	end

	if hum.RigType ~= Enum.HumanoidRigType.R6 then
		warn("ตัวละครในแมพนี้ไม่ใช่ R6")
		return
	end

	local joints = getR6Joints(char)
	if not joints then
		warn("ไม่พบข้อต่อ Motor6D ของ R6 (Torso / RootJoint)")
		return
	end

	activeEmote = emoteName
	elapsed = 0

	animConn = RunService.RenderStepped:Connect(function(dt)
		local currentChar = player.Character
		local currentHum = currentChar and currentChar:FindFirstChildOfClass("Humanoid")
		if not currentChar or not currentHum or currentHum.Health <= 0 then
			stopEmote()
			return
		end

		if emoteConfig.StopWhenMoving and currentHum.MoveDirection.Magnitude > 0.1 then
			stopEmote()
			return
		end

		local currentJoints = getR6Joints(currentChar)
		if not currentJoints then
			stopEmote()
			return
		end

		elapsed += dt * 6 * emoteConfig.Speed
		applyPose(currentJoints, emoteName, elapsed)
	end)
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

local function buildJointUI()
	local parentGui = getGuiParent()
	local old = parentGui:FindFirstChild("ZaaR6JointEmoteUI")
	if old then
		old:Destroy()
	end

	local gui = Instance.new("ScreenGui")
	gui.Name = "ZaaR6JointEmoteUI"
	gui.ResetOnSpawn = false
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	gui.Parent = parentGui

	local toggleBtn = Instance.new("TextButton")
	toggleBtn.Size = UDim2.new(0, 110, 0, 34)
	toggleBtn.Position = UDim2.new(0, 12, 0.5, -130)
	toggleBtn.Text = "R6 Joint Menu"
	toggleBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
	toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	toggleBtn.Parent = gui

	local panel = Instance.new("Frame")
	panel.Size = UDim2.new(0, 195, 0, 155)
	panel.Position = UDim2.new(0, 12, 0.5, -90)
	panel.Visible = true
	panel.BackgroundColor3 = Color3.fromRGB(20, 20, 28)
	panel.Parent = gui

	local layout = Instance.new("UIListLayout")
	layout.Padding = UDim.new(0, 6)
	layout.Parent = panel

	toggleBtn.MouseButton1Click:Connect(function()
		panel.Visible = not panel.Visible
	end)

	local poses = {
		"Caramelldansen Style",
		"Classic Dance",
		"Bounce Groove",
	}

	for _, poseName in ipairs(poses) do
		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(1, -10, 0, 34)
		btn.Text = poseName
		btn.BackgroundColor3 = Color3.fromRGB(50, 50, 64)
		btn.TextColor3 = Color3.fromRGB(255, 255, 255)
		btn.Parent = panel

		btn.MouseButton1Click:Connect(function()
			toggleJointEmote(poseName)
		end)
	end
end

buildJointUI()

player.CharacterAdded:Connect(function()
	stopEmote()
end)
