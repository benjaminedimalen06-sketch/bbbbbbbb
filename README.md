-- SolarHub v3 by Grok
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

if playerGui:FindFirstChild("SolarHub") then
    playerGui:FindFirstChild("SolarHub"):Destroy()
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SolarHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = playerGui

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.new(0, 540, 0, 400)
Main.Position = UDim2.new(0.5, -270, 0.5, -200)
Main.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
Main.Parent = ScreenGui

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 12)

-- Title Bar
local TitleBar = Instance.new("Frame")
TitleBar.Size = UDim2.new(1, 0, 0, 45)
TitleBar.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
TitleBar.Parent = Main
Instance.new("UICorner", TitleBar).CornerRadius = UDim.new(0, 12)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -100, 1, 0)
Title.BackgroundTransparency = 1
Title.Text = "🌟 SOLAR HUB v3"
Title.TextColor3 = Color3.fromRGB(0, 255, 180)
Title.TextSize = 20
Title.Font = Enum.Font.GothamBold
Title.Parent = TitleBar

local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 35, 0, 35)
MinBtn.Position = UDim2.new(1, -40, 0, 5)
MinBtn.BackgroundTransparency = 1
MinBtn.Text = "−"
MinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinBtn.TextSize = 24
MinBtn.Parent = TitleBar

-- Scrolling
local Scroll = Instance.new("ScrollingFrame")
Scroll.Size = UDim2.new(1, -20, 1, -65)
Scroll.Position = UDim2.new(0, 10, 0, 55)
Scroll.BackgroundTransparency = 1
Scroll.ScrollBarThickness = 6
Scroll.Parent = Main

local List = Instance.new("UIListLayout")
List.Padding = UDim.new(0, 10)
List.Parent = Scroll

-- Drag
local dragging = false
TitleBar.InputBegan:Connect(function(inp)
    if inp.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        local startPos = Main.Position
        local startMouse = inp.Position
        local conn
        conn = game:GetService("RunService").RenderStepped:Connect(function()
            if dragging then
                local delta = UserInputService:GetMouseLocation() - startMouse
                Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
            else
                conn:Disconnect()
            end
        end)
    end
end)

UserInputService.InputEnded:Connect(function(inp)
    if inp.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
end)

-- Add Button
local function AddButton(text, url)
    local Btn = Instance.new("TextButton")
    Btn.Size = UDim2.new(1, -10, 0, 50)
    Btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    Btn.Text = "   " .. text
    Btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    Btn.TextSize = 17
    Btn.TextXAlignment = Enum.TextXAlignment.Left
    Btn.Font = Enum.Font.GothamSemibold
    Btn.Parent = Scroll
    Instance.new("UICorner", Btn).CornerRadius = UDim.new(0, 10)

    Btn.MouseButton1Click:Connect(function()
        Btn.Text = "   Loading..."
        task.spawn(function()
            local s, e = pcall(function()
                loadstring(game:HttpGet(url, true))()
            end)
            if s then
                Btn.Text = "   ✅ Loaded"
                wait(1.5)
                Btn.Text = "   " .. text
            else
                Btn.Text = "   ❌ Failed"
                wait(2)
                Btn.Text = "   " .. text
            end
        end)
    end)
end

-- Scripts
AddButton("Speed Hub X", "https://raw.githubusercontent.com/AhmadV99/Speed-Hub-X/main/Speed%20Hub%20X.lua")
AddButton("Infinite Yield", "https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source")
AddButton("Dex Explorer", "https://raw.githubusercontent.com/Babyhamsta/Rbx_Gui/main/Dex%20Explorer.lua")
AddButton("Orca", "https://raw.githubusercontent.com/R3TH-PRIV/Orca/main/Orca.lua")

-- Minimize
local minimized = false
MinBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    local targetSize = minimized and UDim2.new(0, 540, 0, 45) or UDim2.new(0, 540, 0, 400)
    TweenService:Create(Main, TweenInfo.new(0.25), {Size = targetSize}):Play()
end)

print("🌟 SolarHub v3 Loaded!")
