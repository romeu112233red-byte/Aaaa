-- Coloque este script em StarterGui

local Players = game:GetService("Players")
local player = Players.LocalPlayer

-- Criar o painel na tela
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AutoFarmPanel"
screenGui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 300, 0, 320)
frame.Position = UDim2.new(0, 20, 0, 100)
frame.BackgroundColor3 = Color3.fromRGB(255, 200, 220)
frame.Parent = screenGui

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.Parent = frame
UIListLayout.Padding = UDim.new(0, 10)

function createButton(text)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -20, 0, 40)
    button.Text = text
    button.BackgroundColor3 = Color3.fromRGB(220, 220, 255)
    button.Font = Enum.Font.SourceSans
    button.TextSize = 20
    button.TextColor3 = Color3.fromRGB(40,40,40)
    button.Parent = frame
    return button
end

local autoCoins = false
local autoGrass = false
local immortal = false

-- Auto Coins button
local autoCoinsBtn = createButton("Auto Coins: OFF")
autoCoinsBtn.MouseButton1Click:Connect(function()
    autoCoins = not autoCoins
    autoCoinsBtn.Text = "Auto Coins: " .. (autoCoins and "ON" or "OFF")
end)

-- Auto Grass Cut button
local autoGrassBtn = createButton("Auto Grass Cut: OFF")
autoGrassBtn.MouseButton1Click:Connect(function()
    autoGrass = not autoGrass
    autoGrassBtn.Text = "Auto Grass Cut: " .. (autoGrass and "ON" or "OFF")
end)

-- Immortal button
local immortalBtn = createButton("Immortal: OFF")
immortalBtn.MouseButton1Click:Connect(function()
    immortal = not immortal
    immortalBtn.Text = "Immortal: " .. (immortal and "ON" or "OFF")
    if immortal then
        -- Tornar imortal (exemplo simples)
        if player.Character and player.Character:FindFirstChild("Humanoid") then
            player.Character.Humanoid:GetPropertyChangedSignal("Health"):Connect(function()
                if immortal and player.Character.Humanoid.Health < player.Character.Humanoid.MaxHealth then
                    player.Character.Humanoid.Health = player.Character.Humanoid.MaxHealth
                end
            end)
        end
    end
end)

-- Get Legendary Sword button
local swordBtn = createButton("Get Legendary Sword")
swordBtn.MouseButton1Click:Connect(function()
    -- Exemplo de obtenção: você deve ajustar para o seu sistema de armas
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    if ReplicatedStorage:FindFirstChild("LegendarySword") then
        local sword = ReplicatedStorage.LegendarySword:Clone()
        sword.Parent = player.Backpack
    end
end)

-- Auto farming loop
game:GetService("RunService").RenderStepped:Connect(function()
    -- Você precisa adaptar/ligar os sistemas do seu jogo aqui!
    if autoCoins then
        -- Por exemplo, adicionar moedas:
        player.leaderstats.Coins.Value = player.leaderstats.Coins.Value + 1
    end
    if autoGrass then
        -- Por exemplo, aumentar a grama cortada:
        if player.leaderstats:FindFirstChild("GrassCut") then
            player.leaderstats.GrassCut.Value = player.leaderstats.GrassCut.Value + 1
        end
    end
end)
