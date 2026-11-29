local Players = game:GetService("Players")
local TextChatService = game:GetService("TextChatService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer

-- ฟังก์ชันส่งคำสั่ง /e เข้าแชทอัตโนมัติ (รองรับทั้ง TextChatService ใหม่ และระบบแชทเก่า)
local function sendChatCommand(cmd: string)
	-- 1. ลองส่งผ่าน TextChatService (ระบบแชทใหม่ของ Roblox)
	local sentViaNewChat = false
	pcall(function()
		if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
			local textChannels = TextChatService:FindFirstChild("TextChannels")
			local generalChannel = textChannels and textChannels:FindFirstChild("RBXGeneral")
			if generalChannel then
				generalChannel:SendAsync(cmd)
				sentViaNewChat = true
			end
		end
	end)

	if sentViaNewChat then
		return
	end

	-- 2. สำรอง: ส่งผ่านระบบแชทเก่า (SayMessageRequest)
	pcall(function()
		local chatEvents = ReplicatedStorage:FindFirstChild("DefaultChatSystemChatEvents")
		local sayMsg = chatEvents and chatEvents:FindFirstChild("SayMessageRequest")
		if sayMsg then
			sayMsg:FireServer(cmd, "All")
		end
	end)
end

-- หาที่วาง GUI ให้รองรับทั้ง Delta (CoreGui) และ PlayerGui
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

local parentGui = getGuiParent()

-- ลบตัวเก่าถ้าเคยรันซ้ำ
local oldGui = parentGui:FindFirstChild("Joshjozo_GUI")
if oldGui then
	oldGui:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "Joshjozo_GUI"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = parentGui

-- ปุ่มไอคอนเปิด/ปิดเมนู คำว่า "xxx"
local toggleIcon = Instance.new("TextButton")
toggleIcon.Name = "ToggleIcon"
toggleIcon.Size = UDim2.new(0, 56, 0, 36)
toggleIcon.Position = UDim2.new(0, 16, 0.5, -155)
toggleIcon.BackgroundColor3 = Color3.fromRGB(0, 220, 235) -- สีไซแอน
toggleIcon.BorderSizePixel = 2
toggleIcon.BorderColor3 = Color3.fromRGB(255, 255, 255) -- กรอบสีขาวเหลี่ยม
toggleIcon.Text = "xxx"
toggleIcon.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleIcon.TextStrokeTransparency = 0.5
toggleIcon.Font = Enum.Font.GothamBold
toggleIcon.TextSize = 16
toggleIcon.Draggable = true
toggleIcon.Active = true
toggleIcon.Parent = screenGui

-- หน้าต่างหลัก Joshjozo GUI
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 210, 0, 265)
mainFrame.Position = UDim2.new(0, 16, 0.5, -110)
mainFrame.BackgroundColor3 = Color3.fromRGB(0, 220, 235) -- พื้นหลังสีไซแอน
mainFrame.BorderSizePixel = 3
mainFrame.BorderColor3 = Color3.fromRGB(255, 255, 255) -- กรอบสีขาวเหลี่ยม
mainFrame.Visible = true
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Parent = screenGui

-- แถบหัวข้อด้านบน
local titleLabel = Instance.new("TextLabel")
titleLabel.Name = "Title"
titleLabel.Size = UDim2.new(1, 0, 0, 34)
titleLabel.Position = UDim2.new(0, 0, 0, 0)
titleLabel.BackgroundColor3 = Color3.fromRGB(0, 185, 200)
titleLabel.BorderSizePixel = 2
titleLabel.BorderColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.Text = "Joshjozo GUI"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextStrokeTransparency = 0.45
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 16
titleLabel.Parent = mainFrame

-- พื้นที่วางปุ่มทั้ง 6 ปุ่ม
local buttonContainer = Instance.new("Frame")
buttonContainer.Name = "Buttons"
buttonContainer.Size = UDim2.new(1, -16, 1, -46)
buttonContainer.Position = UDim2.new(0, 8, 0, 40)
buttonContainer.BackgroundTransparency = 1
buttonContainer.Parent = mainFrame

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 6)
listLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
listLayout.SortOrder = Enum.SortOrder.LayoutOrder
listLayout.Parent = buttonContainer

-- รายการปุ่มทั้ง 6 ปุ่มตามลำดับ
local commands = {
	{ Label = "/e wave", Cmd = "/e wave" },
	{ Label = "/e point", Cmd = "/e point" },
	{ Label = "/e cheer", Cmd = "/e cheer" },
	{ Label = "/e dance1", Cmd = "/e dance1" },
	{ Label = "/e dance2", Cmd = "/e dance2" },
	{ Label = "/e dance3", Cmd = "/e dance3" },
}

for index, item in ipairs(commands) do
	local btn = Instance.new("TextButton")
	btn.Name = "Btn_" .. index
	btn.LayoutOrder = index
	btn.Size = UDim2.new(1, 0, 0, 31)
	btn.BackgroundColor3 = Color3.fromRGB(0, 175, 190)
	btn.BorderSizePixel = 2
	btn.BorderColor3 = Color3.fromRGB(255, 255, 255) -- กรอบสีขาวเหลี่ยม
	btn.Text = item.Label
	btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	btn.TextStrokeTransparency = 0.5
	btn.Font = Enum.Font.GothamSemibold
	btn.TextSize = 14
	btn.Parent = buttonContainer

	btn.MouseButton1Click:Connect(function()
		sendChatCommand(item.Cmd)
	end)
end

-- กดไอคอน "xxx" เพื่อเปิด/ปิดหน้าต่าง Joshjozo GUI
toggleIcon.MouseButton1Click:Connect(function()
	mainFrame.Visible = not mainFrame.Visible
end)
