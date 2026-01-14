-- Coloque isso em StarterGui > ScreenGui chamado "RD_HUB"

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "RD_HUB"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

local Frame = Instance.new("Frame")
Frame.Size = UDim2.new(0, 200, 0, 100)
Frame.Position = UDim2.new(0, 10, 0, 10)
Frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Frame.Parent = ScreenGui

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 30)
Title.BackgroundTransparency = 1
Title.Text = "RD - HUB"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 24
Title.Parent = Frame

local ToggleButton = Instance.new("TextButton")
ToggleButton.Size = UDim2.new(1, -20, 0, 40)
ToggleButton.Position = UDim2.new(0, 10, 0, 40)
ToggleButton.Text = "Ativar"
ToggleButton.BackgroundColor3 = Color3.fromRGB(50, 150, 50)
ToggleButton.TextColor3 = Color3.new(1, 1, 1)
ToggleButton.Font = Enum.Font.SourceSansBold
ToggleButton.TextSize = 22
ToggleButton.Parent = Frame

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local RunService = game:GetService("RunService")

local toggle = false -- estado do aimbot/ESP
local enemiesFolder = workspace:WaitForChild("Enemies")

-- Função para pegar inimigo mais próximo
local function getClosestEnemy()
    local closest
    local shortest = math.huge

    for _, enemy in pairs(enemiesFolder:GetChildren()) do
        if enemy:FindFirstChild("Head") and enemy:FindFirstChild("Humanoid") then
            if enemy.Humanoid.Health > 0 then
                local pos, onScreen = Camera:WorldToViewportPoint(enemy.Head.Position)
                if onScreen then
                    local dist = (Vector2.new(pos.X, pos.Y) -
                        Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)).Magnitude

                    if dist < shortest then
                        shortest = dist
                        closest = enemy
                    end
                end
            end
        end
    end

    return closest
end

-- Função para aplicar ESP
local function applyESP()
    for _, enemy in pairs(enemiesFolder:GetChildren()) do
        if enemy:FindFirstChild("Head") and not enemy:FindFirstChild("Highlight") then
            local highlight = Instance.new("Highlight")
            highlight.Name = "Highlight"
            highlight.FillColor = Color3.fromRGB(255, 0, 0)
            highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
            highlight.FillTransparency = 0.5
            highlight.Parent = enemy
        end
    end
end

-- Remover ESP
local function removeESP()
    for _, enemy in pairs(enemiesFolder:GetChildren()) do
        local highlight = enemy:FindFirstChild("Highlight")
        if highlight then
            highlight:Destroy()
        end
    end
end

-- Controle do aimbot
local connection
local function enableAimbot()
    if connection then connection:Disconnect() end

    connection = UserInputService.InputBegan:Connect(function(input, gp)
        if gp then return end
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            local target = getClosestEnemy()
            if target then
                target.Humanoid.Health = 0
            end
        end
    end)
    applyESP()
end

local function disableAimbot()
    if connection then
        connection:Disconnect()
        connection = nil
    end
    removeESP()
end

-- GUI toggle
local playerGui = LocalPlayer:WaitForChild("PlayerGui")
local RD_HUB = playerGui:WaitForChild("RD_HUB")
local toggleBtn = RD_HUB.Frame:WaitForChild("TextButton")

toggleBtn.MouseButton1Click:Connect(function()
    toggle = not toggle
    if toggle then
        toggleBtn.Text = "Desativar"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
        enableAimbot()
    else
        toggleBtn.Text = "Ativar"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(50, 150, 50)
        disableAimbot()
    end
end)
