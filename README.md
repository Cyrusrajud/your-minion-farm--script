-- === SETTINGS ===
local clickDelay = 0.1 -- seconds between auto clicks
local buyDelay = 1     -- seconds between auto buys

local oresList = {"blazestone", "bloodcrystal", "necrorite", "luxite", "voidium"}
local minionsList = {"chillMinion", "broadcastMinion", "explorerMinion", "infernoMinion", "businessMinion" , "mysticMinion"}

-- === SERVICES ===
local player = game.Players.LocalPlayer
local rs = game:GetService("ReplicatedStorage")

local oreClickEvent = rs:WaitForChild("Izc"):WaitForChild("Events"):WaitForChild("RE"):WaitForChild("oreExtractorClick")
local buyMinionRF = rs:WaitForChild("Izc"):WaitForChild("Events"):WaitForChild("RF"):WaitForChild("buyMinionShop")
local buyOreRF = rs:WaitForChild("Izc"):WaitForChild("Events"):WaitForChild("RF"):WaitForChild("buyOreShop")

-- === MAIN UI CONTAINER ===
local gui = Instance.new("ScreenGui")
gui.Parent = player:WaitForChild("PlayerGui")

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 220, 0, 250)
mainFrame.Position = UDim2.new(0.5, -110, 0.4, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
mainFrame.Active = true
mainFrame.Draggable = true -- makes it draggable
mainFrame.Parent = gui

-- === FUNCTION TO MAKE BUTTONS ===
local function createButton(text, yPos)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 200, 0, 40)
    btn.Position = UDim2.new(0, 10, 0, yPos)
    btn.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    btn.Text = text .. ": OFF"
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 18
    btn.Parent = mainFrame
    return btn
end

local autoClickBtn = createButton("Auto Click", 10)
local autoMinionBtn = createButton("Auto Buy Minions", 60)
local autoOreBtn = createButton("Auto Buy Ores", 110)

-- === CREDITS LABEL ===
local creditLabel = Instance.new("TextLabel")
creditLabel.Size = UDim2.new(0, 200, 0, 30)
creditLabel.Position = UDim2.new(0, 10, 0, 200)
creditLabel.BackgroundTransparency = 1
creditLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
creditLabel.Text = "Youtube : Mr_Scripts"
creditLabel.Font = Enum.Font.SourceSansBold
creditLabel.TextSize = 16
creditLabel.Parent = mainFrame

-- === TOGGLE STATES ===
local autoClick = false
local autoBuyMinions = false
local autoBuyOres = false
local currentMinionIndex = 1
local currentOreIndex = 1

-- === TOGGLE FUNCTION ===
local function toggle(button, stateVar)
    local newState = not stateVar
    if newState then
        button.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
        button.Text = button.Text:gsub("OFF", "ON")
    else
        button.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
        button.Text = button.Text:gsub("ON", "OFF")
    end
    return newState
end

-- === BUTTON CONNECTIONS ===
autoClickBtn.MouseButton1Click:Connect(function()
    autoClick = toggle(autoClickBtn, autoClick)
end)

autoMinionBtn.MouseButton1Click:Connect(function()
    autoBuyMinions = toggle(autoMinionBtn, autoBuyMinions)
end)

autoOreBtn.MouseButton1Click:Connect(function()
    autoBuyOres = toggle(autoOreBtn, autoBuyOres)
end)

-- === LOOPS ===
task.spawn(function()
    while true do
        if autoClick then
            oreClickEvent:FireServer(1)
        end
        task.wait(clickDelay)
    end
end)

task.spawn(function()
    while true do
        if autoBuyMinions then
            buyMinionRF:InvokeServer(minionsList[currentMinionIndex])
            currentMinionIndex = (currentMinionIndex % #minionsList) + 1
        end
        task.wait(buyDelay)
    end
end)

task.spawn(function()
    while true do
        if autoBuyOres then
            buyOreRF:InvokeServer(oresList[currentOreIndex])
            currentOreIndex = (currentOreIndex % #oresList) + 1
        end
        task.wait(buyDelay)
    end
end)
