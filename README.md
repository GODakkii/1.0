-- AK.GUI - vfly GUI機能（PC/モバイル切り替え対応）
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local SoundService = game:GetService("SoundService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- 音声アセットID
local START_SOUND_ID = "1837769261" -- スクリプト読み込み時の音声
local BUTTON_SOUND_ID = "115916891254154" -- ボタン操作時の音声

-- 音声再生関数
local function playSound(soundId)
    local sound = Instance.new("Sound")
    sound.SoundId = "rbxassetid://" .. soundId
    sound.Parent = SoundService
    sound:Play()

    sound.Ended:Connect(function()
        sound:Destroy()
    end)
end

-- スクリプト読み込み時の音声再生
playSound(START_SOUND_ID)

-- vfly変数
local flying = false
local noclip = false
local flySpeed = 50
local bodyVelocity
local bodyGyro
local flyConnection

-- タッチコントロール変数
local touchControls = {
    forward = false,
    backward = false,
    left = false,
    right = false,
    up = false,
    down = false
}

-- ジョイスティック変数
local joyStickActive = false
local joyStickPosition
local joyStickCenter
local joyStickRadius = 40
local joyStick

-- モード変数
local isMobileMode = false
local touchControlGui

-- vfly機能
local function startFly()
    if flying then return end
    
    local character = player.Character or player.CharacterAdded:Wait()
    local humanoid = character:WaitForChild("Humanoid")
    humanoid.PlatformStand = true
    
    -- BodyVelocityとBodyGyroを作成
    bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.Velocity = Vector3.new(0, 0, 0)
    bodyVelocity.MaxForce = Vector3.new(4000, 4000, 4000)
    bodyVelocity.Parent = character:FindFirstChild("HumanoidRootPart") or character:WaitForChild("HumanoidRootPart")
    
    bodyGyro = Instance.new("BodyGyro")
    bodyGyro.MaxTorque = Vector3.new(50000, 50000, 50000)
    bodyGyro.P = 1000
    bodyGyro.D = 50
    bodyGyro.Parent = character:FindFirstChild("HumanoidRootPart") or character:WaitForChild("HumanoidRootPart")
    
    flying = true
    
    -- 飛行ループ
    flyConnection = RunService.Heartbeat:Connect(function()
        if not flying or not character:FindFirstChild("HumanoidRootPart") then
            if flyConnection then
                flyConnection:Disconnect()
            end
            return
        end
        
        local rootPart = character.HumanoidRootPart
        local camera = workspace.CurrentCamera
        
        -- カメラの方向に基づいて移動
        bodyGyro.CFrame = camera.CFrame
        
        local moveDirection = Vector3.new(0, 0, 0)
        
        -- キー入力による移動（PCモード時）
        if not isMobileMode then
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then
                moveDirection = moveDirection + camera.CFrame.LookVector
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then
                moveDirection = moveDirection - camera.CFrame.LookVector
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then
                moveDirection = moveDirection - camera.CFrame.RightVector
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then
                moveDirection = moveDirection + camera.CFrame.RightVector
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
                moveDirection = moveDirection + Vector3.new(0, 1, 0)
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
                moveDirection = moveDirection - Vector3.new(0, 1, 0)
            end
        end
        
        -- タッチ入力（モバイルモード時）
        if isMobileMode then
            if touchControls.forward then
                moveDirection = moveDirection + camera.CFrame.LookVector
            end
            if touchControls.backward then
                moveDirection = moveDirection - camera.CFrame.LookVector
            end
            if touchControls.left then
                moveDirection = moveDirection - camera.CFrame.RightVector
            end
            if touchControls.right then
                moveDirection = moveDirection + camera.CFrame.RightVector
            end
            if touchControls.up then
                moveDirection = moveDirection + Vector3.new(0, 1, 0)
            end
            if touchControls.down then
                moveDirection = moveDirection - Vector3.new(0, 1, 0)
            end
            
            -- ジョイスティック入力
            if joyStickActive and joyStickPosition then
                local delta = joyStickPosition - joyStickCenter
                local magnitude = delta.Magnitude
                
                if magnitude > 5 then
                    local direction = delta.Unit
                    local power = math.min(magnitude / joyStickRadius, 1.0)
                    
                    -- ジョイスティックの方向に基づいて移動
                    moveDirection = moveDirection + (camera.CFrame.LookVector * direction.Y * power)
                    moveDirection = moveDirection + (camera.CFrame.RightVector * direction.X * power)
                end
            end
        end
        
        -- 速度を適用
        if moveDirection.Magnitude > 0 then
            moveDirection = moveDirection.Unit * flySpeed
        end
        
        bodyVelocity.Velocity = moveDirection
        
        -- noclip処理
        if noclip then
            for _, part in pairs(character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    end)
end

local function stopFly()
    flying = false
    
    if flyConnection then
        flyConnection:Disconnect()
    end
    
    local character = player.Character
    if character then
        local humanoid = character:FindFirstChild("Humanoid")
        if humanoid then
            humanoid.PlatformStand = false
        end
        
        local rootPart = character:FindFirstChild("HumanoidRootPart")
        if rootPart then
            if bodyVelocity and bodyVelocity.Parent then
                bodyVelocity:Destroy()
            end
            if bodyGyro and bodyGyro.Parent then
                bodyGyro:Destroy()
            end
        end
    end
end

local function toggleFly()
    if flying then
        stopFly()
        return "❌ Fly OFF"
    else
        startFly()
        return "✅ Fly ON"
    end
end

local function toggleNoclip()
    noclip = not noclip
    
    -- キャラクターのコリジョンを設定
    local character = player.Character
    if character then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = not noclip
            end
        end
    end
    
    return noclip and "✅ Noclip ON" or "❌ Noclip OFF"
end

local function changeFlySpeed(amount)
    flySpeed = math.max(1, math.min(200, flySpeed + amount))
    return "Speed: " .. flySpeed
end

-- モード切り替え関数
local function toggleMobileMode()
    isMobileMode = not isMobileMode
    
    if touchControlGui then
        touchControlGui.Enabled = isMobileMode
    end
    
    if isMobileMode then
        return "📱 Mobile Mode"
    else
        return "🖥️ PC Mode"
    end
end

-- GUI作成
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "vfly_GUI"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = playerGui

-- メインフレーム
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 200, 0, 200)
mainFrame.Position = UDim2.new(0, 10, 0, 10)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
mainFrame.BorderSizePixel = 0
mainFrame.BackgroundTransparency = 0.05
mainFrame.Parent = screenGui

-- 角丸
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = mainFrame

-- ボーダー
local border = Instance.new("UIStroke")
border.Color = Color3.fromRGB(80, 80, 120)
border.Thickness = 2
border.Parent = mainFrame

-- タイトル
local title = Instance.new("TextLabel")
title.Name = "Title"
title.Size = UDim2.new(1, 0, 0, 25)
title.Position = UDim2.new(0, 0, 0, 0)
title.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
title.TextColor3 = Color3.fromRGB(220, 220, 255)
title.Text = "🪐vfly GUI🪐"
title.Font = Enum.Font.GothamBold
title.TextSize = 14
title.Parent = mainFrame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 10)
titleCorner.Parent = title

-- 作者表示
local authorLabel = Instance.new("TextLabel")
authorLabel.Name = "AuthorLabel"
authorLabel.Size = UDim2.new(1, 0, 0, 15)
authorLabel.Position = UDim2.new(0, 0, 0, 25)
authorLabel.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
authorLabel.TextColor3 = Color3.fromRGB(180, 180, 220)
authorLabel.Text = "by GOD_akkii"
authorLabel.Font = Enum.Font.Gotham
authorLabel.TextSize = 10
authorLabel.Parent = mainFrame

local authorCorner = Instance.new("UICorner")
authorCorner.CornerRadius = UDim.new(0, 5)
authorCorner.Parent = authorLabel

-- コントロールボタンコンテナ（3列レイアウト）
local controlContainer = Instance.new("Frame")
controlContainer.Name = "ControlContainer"
controlContainer.Size = UDim2.new(1, -20, 0, 20)
controlContainer.Position = UDim2.new(0, 10, 1, -25)
controlContainer.BackgroundTransparency = 1
controlContainer.Parent = mainFrame

-- コントロールボタンのレイアウト（3列）
local controlLayout = Instance.new("UIGridLayout")
controlLayout.CellSize = UDim2.new(0.333, -5, 1, 0)
controlLayout.CellPadding = UDim2.new(0, 5, 0, 0)
controlLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
controlLayout.Parent = controlContainer

-- Hideボタン
local toggleButton = Instance.new("TextButton")
toggleButton.Name = "ToggleButton"
toggleButton.Size = UDim2.new(1, 0, 1, 0)
toggleButton.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
toggleButton.TextColor3 = Color3.fromRGB(200, 200, 255)
toggleButton.Text = "Hide"
toggleButton.Font = Enum.Font.Gotham
toggleButton.TextSize = 10
toggleButton.Parent = controlContainer

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 6)
toggleCorner.Parent = toggleButton

-- Pinボタン
local pinButton = Instance.new("TextButton")
pinButton.Name = "PinButton"
pinButton.Size = UDim2.new(1, 0, 1, 0)
pinButton.BackgroundColor3 = Color3.fromRGB(160, 100, 220)
pinButton.TextColor3 = Color3.fromRGB(255, 255, 255)
pinButton.Text = "Fixed GUI"
pinButton.Font = Enum.Font.Gotham
pinButton.TextSize = 10
pinButton.Parent = controlContainer

local pinCorner = Instance.new("UICorner")
pinCorner.CornerRadius = UDim.new(0, 6)
pinCorner.Parent = pinButton

-- PC/Mobileモード切り替えボタン
local modeButton = Instance.new("TextButton")
modeButton.Name = "ModeButton"
modeButton.Size = UDim2.new(1, 0, 1, 0)
modeButton.BackgroundColor3 = Color3.fromRGB(80, 120, 200)
modeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
modeButton.Text = "PC/Mobile"
modeButton.Font = Enum.Font.Gotham
modeButton.TextSize = 9
modeButton.Parent = controlContainer

local modeCorner = Instance.new("UICorner")
modeCorner.CornerRadius = UDim.new(0, 6)
modeCorner.Parent = modeButton

-- ボタンコンテナ
local buttonContainer = Instance.new("Frame")
buttonContainer.Name = "ButtonContainer"
buttonContainer.Size = UDim2.new(1, -20, 1, -85)
buttonContainer.Position = UDim2.new(0, 10, 0, 45)
buttonContainer.BackgroundTransparency = 1
buttonContainer.Visible = true
buttonContainer.Parent = mainFrame

-- ボタンレイアウト
local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 6)
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
layout.VerticalAlignment = Enum.VerticalAlignment.Top
layout.Parent = buttonContainer

-- ボタン作成関数
function createButton(text, color)
    local button = Instance.new("TextButton")
    button.Name = text .. "Button"
    button.Size = UDim2.new(1, 0, 0, 28)
    button.BackgroundColor3 = color
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.Text = text
    button.Font = Enum.Font.Gotham
    button.TextSize = 12
    button.AutoButtonColor = true

    local buttonCorner = Instance.new("UICorner")
    buttonCorner.CornerRadius = UDim.new(0, 6)
    buttonCorner.Parent = button

    return button
end

-- Flyボタン
local flyButton = createButton("Fly ON/OFF", Color3.fromRGB(0, 120, 255))
flyButton.Parent = buttonContainer

-- Speed Upボタン
local speedUpButton = createButton("Speed +", Color3.fromRGB(0, 180, 60))
speedUpButton.Parent = buttonContainer

-- Speed Downボタン
local speedDownButton = createButton("Speed -", Color3.fromRGB(255, 140, 0))
speedDownButton.Parent = buttonContainer

-- Noclipボタン
local noclipButton = createButton("Noclip ON/OFF", Color3.fromRGB(220, 60, 60))
noclipButton.Parent = buttonContainer

-- ステータス表示
local statusLabel = Instance.new("TextLabel")
statusLabel.Name = "StatusLabel"
statusLabel.Size = UDim2.new(1, -10, 0, 15)
statusLabel.Position = UDim2.new(0, 5, 1, -50)
statusLabel.BackgroundTransparency = 1
statusLabel.TextColor3 = Color3.fromRGB(180, 180, 220)
statusLabel.Text = "Ready - Speed: " .. flySpeed .. " - PC Mode"
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 10
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.Parent = mainFrame

-- タッチコントロールGUI（モバイルモード時のみ表示）
touchControlGui = Instance.new("ScreenGui")
touchControlGui.Name = "TouchControlGUI"
touchControlGui.ResetOnSpawn = false
touchControlGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
touchControlGui.Enabled = false  -- 初期状態では非表示
touchControlGui.Parent = playerGui

-- ジョイスティックベース
local joyStickBase = Instance.new("Frame")
joyStickBase.Name = "JoyStickBase"
joyStickBase.Size = UDim2.new(0, 120, 0, 120)
joyStickBase.Position = UDim2.new(0, 20, 1, -140)
joyStickBase.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
joyStickBase.BackgroundTransparency = 0.3
joyStickBase.BorderSizePixel = 0
joyStickBase.Parent = touchControlGui

local joyStickBaseCorner = Instance.new("UICorner")
joyStickBaseCorner.CornerRadius = UDim.new(1, 0)
joyStickBaseCorner.Parent = joyStickBase

local joyStickBaseStroke = Instance.new("UIStroke")
joyStickBaseStroke.Color = Color3.fromRGB(80, 80, 120)
joyStickBaseStroke.Thickness = 2
joyStickBaseStroke.Parent = joyStickBase

-- ジョイスティック
joyStick = Instance.new("Frame")
joyStick.Name = "JoyStick"
joyStick.Size = UDim2.new(0, 50, 0, 50)
joyStick.Position = UDim2.new(0.5, -25, 0.5, -25)
joyStick.BackgroundColor3 = Color3.fromRGB(80, 80, 150)
joyStick.BackgroundTransparency = 0.2
joyStick.BorderSizePixel = 0
joyStick.Parent = joyStickBase

local joyStickCorner = Instance.new("UICorner")
joyStickCorner.CornerRadius = UDim.new(1, 0)
joyStickCorner.Parent = joyStick

local joyStickStroke = Instance.new("UIStroke")
joyStickStroke.Color = Color3.fromRGB(120, 120, 200)
joyStickStroke.Thickness = 2
joyStickStroke.Parent = joyStick

-- 上下移動ボタンコンテナ
local verticalControlContainer = Instance.new("Frame")
verticalControlContainer.Name = "VerticalControlContainer"
verticalControlContainer.Size = UDim2.new(0, 80, 0, 160)
verticalControlContainer.Position = UDim2.new(1, -100, 1, -340)
verticalControlContainer.BackgroundTransparency = 1
verticalControlContainer.Parent = touchControlGui

-- 上昇ボタン
local upButton = Instance.new("TextButton")
upButton.Name = "UpButton"
upButton.Size = UDim2.new(1, 0, 0, 60)
upButton.Position = UDim2.new(0, 0, 0, 0)
upButton.BackgroundColor3 = Color3.fromRGB(60, 120, 60)
upButton.BackgroundTransparency = 0.3
upButton.TextColor3 = Color3.fromRGB(255, 255, 255)
upButton.Text = "↑"
upButton.Font = Enum.Font.GothamBold
upButton.TextSize = 20
upButton.Parent = verticalControlContainer

local upButtonCorner = Instance.new("UICorner")
upButtonCorner.CornerRadius = UDim.new(0, 10)
upButtonCorner.Parent = upButton

local upButtonStroke = Instance.new("UIStroke")
upButtonStroke.Color = Color3.fromRGB(100, 200, 100)
upButtonStroke.Thickness = 2
upButtonStroke.Parent = upButton

-- 下降ボタン
local downButton = Instance.new("TextButton")
downButton.Name = "DownButton"
downButton.Size = UDim2.new(1, 0, 0, 60)
downButton.Position = UDim2.new(0, 0, 0, 80)
downButton.BackgroundColor3 = Color3.fromRGB(120, 60, 60)
downButton.BackgroundTransparency = 0.3
downButton.TextColor3 = Color3.fromRGB(255, 255, 255)
downButton.Text = "↓"
downButton.Font = Enum.Font.GothamBold
downButton.TextSize = 20
downButton.Parent = verticalControlContainer

local downButtonCorner = Instance.new("UICorner")
downButtonCorner.CornerRadius = UDim.new(0, 10)
downButtonCorner.Parent = downButton

local downButtonStroke = Instance.new("UIStroke")
downButtonStroke.Color = Color3.fromRGB(200, 100, 100)
downButtonStroke.Thickness = 2
downButtonStroke.Parent = downButton

-- GUI固定状態の変数
local isGUIPinned = false

-- GUI固定/解除関数
local function toggleGUIPin()
    isGUIPinned = not isGUIPinned

    if isGUIPinned then
        pinButton.Text = "Unpin GUI"
        pinButton.BackgroundColor3 = Color3.fromRGB(120, 80, 180)
        statusLabel.Text = "GUI Fixed - Speed: " .. flySpeed .. " - " .. (isMobileMode and "Mobile Mode" or "PC Mode")
        statusLabel.TextColor3 = Color3.fromRGB(180, 140, 255)
    else
        pinButton.Text = "Fixed GUI"
        pinButton.BackgroundColor3 = Color3.fromRGB(160, 100, 220)
        statusLabel.Text = "GUI Unpinned - Speed: " .. flySpeed .. " - " .. (isMobileMode and "Mobile Mode" or "PC Mode")
        statusLabel.TextColor3 = Color3.fromRGB(180, 180, 220)
    end

    return true, isGUIPinned and "✅ GUI Fixed" or "✅ GUI Unpinned"
end

-- ボタン機能接続（音声再生付き）
flyButton.MouseButton1Click:Connect(function()
    playSound(BUTTON_SOUND_ID)
    local message = toggleFly()
    statusLabel.Text = message .. " - Speed: " .. flySpeed .. " - " .. (isMobileMode and "Mobile Mode" or "PC Mode")
    statusLabel.TextColor3 = flying and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
end)

speedUpButton.MouseButton1Click:Connect(function()
    playSound(BUTTON_SOUND_ID)
    local message = changeFlySpeed(10)
    statusLabel.Text = message .. " - " .. (isMobileMode and "Mobile Mode" or "PC Mode")
    statusLabel.TextColor3 = Color3.fromRGB(255, 200, 100)
end)

speedDownButton.MouseButton1Click:Connect(function()
    playSound(BUTTON_SOUND_ID)
    local message = changeFlySpeed(-10)
    statusLabel.Text = message .. " - " .. (isMobileMode and "Mobile Mode" or "PC Mode")
    statusLabel.TextColor3 = Color3.fromRGB(255, 200, 100)
end)

noclipButton.MouseButton1Click:Connect(function()
    playSound(BUTTON_SOUND_ID)
    local message = toggleNoclip()
    statusLabel.Text = message .. " - Speed: " .. flySpeed .. " - " .. (isMobileMode and "Mobile Mode" or "PC Mode")
    statusLabel.TextColor3 = noclip and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
end)

-- GUI固定ボタン（音声再生付き）
pinButton.MouseButton1Click:Connect(function()
    playSound(BUTTON_SOUND_ID)
    local success, message = toggleGUIPin()
    statusLabel.Text = message .. " - Speed: " .. flySpeed .. " - " .. (isMobileMode and "Mobile Mode" or "PC Mode")
    statusLabel.TextColor3 = Color3.fromRGB(180, 140, 255)
end)

-- モード切り替えボタン（音声再生付き）
modeButton.MouseButton1Click:Connect(function()
    playSound(BUTTON_SOUND_ID)
    local message = toggleMobileMode()
    
    -- ボタンの見た目を更新
    if isMobileMode then
        modeButton.Text = "PC/Mobile"
        modeButton.BackgroundColor3 = Color3.fromRGB(100, 150, 220)
        statusLabel.TextColor3 = Color3.fromRGB(100, 200, 255)
    else
        modeButton.Text = "PC/Mobile"
        modeButton.BackgroundColor3 = Color3.fromRGB(80, 120, 200)
        statusLabel.TextColor3 = Color3.fromRGB(180, 180, 220)
    end
    
    statusLabel.Text = message .. " - Speed: " .. flySpeed
end)

-- トグル機能（音声再生付き）
toggleButton.MouseButton1Click:Connect(function()
    playSound(BUTTON_SOUND_ID)
    if buttonContainer.Visible then
        buttonContainer.Visible = false
        mainFrame.Size = UDim2.new(0, 200, 0, 65)
        toggleButton.Text = "Show"
        statusLabel.Text = "GUI Hidden"
    else
        buttonContainer.Visible = true
        mainFrame.Size = UDim2.new(0, 200, 0, 200)
        toggleButton.Text = "Hide"
        statusLabel.Text = (isGUIPinned and "GUI Fixed" or "GUI Unpinned") .. " - Speed: " .. flySpeed .. " - " .. (isMobileMode and "Mobile Mode" or "PC Mode")
    end
end)

-- ドラッグ機能（マウスとタッチ対応）
local dragging = false
local dragStart, startPos

local function handleDragStart(input)
    if not isGUIPinned then
        dragging = true
        dragStart = input.Position
        startPos = mainFrame.Position

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end

local function handleDrag(input)
    if dragging and not isGUIPinned then
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end

-- マウス入力
title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        handleDragStart(input)
    end
end)

title.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        handleDrag(input)
    end
end)

-- タッチ入力
title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch then
        handleDragStart(input)
    end
end)

title.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch then
        handleDrag(input)
    end
end)

-- タッチコントロール機能
-- ジョイスティック操作
local function updateJoyStick(position)
    if not joyStickActive then return end
    
    local delta = position - joyStickCenter
    local magnitude = delta.Magnitude
    local direction = delta.Unit
    
    if magnitude > joyStickRadius then
        position = joyStickCenter + (direction * joyStickRadius)
        magnitude = joyStickRadius
    end
    
    -- ジョイスティックの視覚的な位置を更新
    joyStick.Position = UDim2.new(
        0, position.X - 25,
        0, position.Y - 25
    )
    
    joyStickPosition = position
end

-- ジョイスティック開始
joyStickBase.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch and isMobileMode then
        joyStickActive = true
        joyStickCenter = Vector2.new(
            joyStickBase.AbsolutePosition.X + joyStickBase.AbsoluteSize.X / 2,
            joyStickBase.AbsolutePosition.Y + joyStickBase.AbsoluteSize.Y / 2
        )
        updateJoyStick(input.Position)
        
        -- 視覚的フィードバック
        local tween = TweenService:Create(joyStick, TweenInfo.new(0.1), {
            BackgroundColor3 = Color3.fromRGB(100, 100, 180),
            BackgroundTransparency = 0.1
        })
        tween:Play()
    end
end)

-- ジョイスティック移動
joyStickBase.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch and joyStickActive and isMobileMode then
        updateJoyStick(input.Position)
    end
end)

-- ジョイスティック終了
joyStickBase.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch and isMobileMode then
        joyStickActive = false
        joyStickPosition = nil
        
        -- ジョイスティックを中央に戻す
        local tween = TweenService:Create(joyStick, TweenInfo.new(0.2), {
            Position = UDim2.new(0.5, -25, 0.5, -25),
            BackgroundColor3 = Color3.fromRGB(80, 80, 150),
            BackgroundTransparency = 0.2
        })
        tween:Play()
    end
end)

-- 上下ボタン操作
local function setupTouchButton(button, controlName)
    button.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch and isMobileMode then
            touchControls[controlName] = true
            
            -- 視覚的フィードバック
            local tween = TweenService:Create(button, TweenInfo.new(0.1), {
                BackgroundTransparency = 0.1
            })
            tween:Play()
        end
    end)
    
    button.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch and isMobileMode then
            touchControls[controlName] = false
            
            -- 視覚的フィードバック
            local tween = TweenService:Create(button, TweenInfo.new(0.1), {
                BackgroundTransparency = 0.3
            })
            tween:Play()
        end
    end)
end

-- 上下ボタンを設定
setupTouchButton(upButton, "up")
setupTouchButton(downButton, "down")

-- 操作方法表示
print("🪐 vfly GUI loaded successfully!")
print("📍 GUI is in top-left corner")
print("🔊 Sound effects enabled")
print("👆 Touch and drag support")
print("🎮 PC Controls: W/S/A/D - Move, Space/Shift - Up/Down")
print("📱 Mobile Controls: JoyStick - Move, Buttons - Up/Down")
print("🔄 Mode Switch: PC/Mobile button to toggle controls")
print("⚡ Current Speed: " .. flySpeed)
print("🔧 Current Mode: PC Mode")

-- スクリプト終了時に飛行を停止
game:GetService("Players").PlayerRemoving:Connect(function(leavingPlayer)
    if leavingPlayer == player then
        stopFly()
    end
end)
