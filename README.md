local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer
local savedPosition = nil

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end

	local character = player.Character or player.CharacterAdded:Wait()
	local root = character:FindFirstChild("HumanoidRootPart")
	if not root then return end

	if input.KeyCode == Enum.KeyCode.K then
		savedPosition = root.CFrame
		print("Đã lưu vị trí!")
	elseif input.KeyCode == Enum.KeyCode.L then
		if savedPosition then
			root.CFrame = savedPosition
			print("Đã dịch chuyển!")
		else
			print("Chưa lưu vị trí.")
		end
	end
end)# Script-tele
