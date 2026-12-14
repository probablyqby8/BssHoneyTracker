-- language: Lua, target: Roblox (Bee Swarm Simulator)
-- Pure Honey Tracker + Atlas Launcher
-- Tracks local and server players' Honey and HPH (Honey Per Hour).

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local safeParent = PlayerGui
if gethui then safeParent = gethui()
elseif game:GetService("CoreGui") then safeParent = game:GetService("CoreGui") end

-- // HELPER FUNCTIONS //
local function parseHoney(val)
    if type(val) == "number" then return val end
    if type(val) ~= "string" then return 0 end
    local cleaned = val:gsub(",", ""):gsub("%s", "")
    local num, suffix = cleaned:match("^([%d%.]+)([KkMmBbTt]?)$")
    if num then
        num = tonumber(num)
        if suffix:lower() == "k" then return num * 1e3 end
        if suffix:lower() == "m" then return num * 1e6 end
        if suffix:lower() == "b" then return num * 1e9 end
        if suffix:lower() == "t" then return num * 1e12 end
        return num
    end
    return tonumber(cleaned) or 0
end

local function formatNum(num)
    if not num or num == 0 then return "0" end
    local absNum = math.abs(num)
    local sign = num < 0 and "-" or ""
    if absNum >= 1e12 then return string.format("%s%.2fT", sign, absNum / 1e12) end
    if absNum >= 1e9 then return string.format("%s%.2fB", sign, absNum / 1e9) end
    if absNum >= 1e6 then return string.format("%s%.2fM", sign, absNum / 1e6) end
    if absNum >= 1e3 then return string.format("%s%.1fK", sign, absNum / 1e3) end
    return tostring(math.floor(num))
end

-- // CORE //
local HoneyHub = {}
HoneyHub.__index = HoneyHub

function HoneyHub.new()
    local self = setmetatable({}, HoneyHub)
    self.connections = {}
    self.playerLabels = {}
    self.playerData = {}
    self.lastUpdate = 0
    self.isUnloaded = false
    self.isVisible = true
    
    self:BuildUI()
    self:StartLoop()
    return self
end

function HoneyHub:BuildUI()
    if safeParent:FindFirstChild("HoneyHubUI") then safeParent.HoneyHubUI:Destroy() end

    self.ScreenGui = Instance.new("ScreenGui")
    self.ScreenGui.Name = "HoneyHubUI"
    self.ScreenGui.ResetOnSpawn = false
    self.ScreenGui.IgnoreGuiInset = true
    self.ScreenGui.DisplayOrder = 9999
    self.ScreenGui.Parent = safeParent

    -- Main Frame
    self.Main = Instance.new("Frame")
    self.Main.Size = UDim2.new(0, 320, 0, 380)
    self.Main.Position = UDim2.new(0, 20, 0.5, -190)
    self.Main.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
    self.Main.BorderSizePixel = 0
    self.Main.ClipsDescendants = true
    self.Main.Parent = self.ScreenGui

    local corner = Instance.new("UICorner"); corner.CornerRadius = UDim.new(0, 8); corner.Parent = self.Main
    local stroke = Instance.new("UIStroke"); stroke.Color = Color3.fromRGB(50, 50, 55); stroke.Thickness = 1; stroke.Parent = self.Main

    -- Header
    local header = Instance.new("Frame")
    header.Size = UDim2.new(1, 0, 0, 35)
    header.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
    header.Parent = self.Main

    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -60, 1, 0); title.Position = UDim2.new(0, 12, 0, 0)
    title.BackgroundTransparency = 1; title.Text = "HONEY TRACKER"
    title.TextColor3 = Color3.fromRGB(255, 255, 255); title.Font = Enum.Font.GothamBold; title.TextSize = 13
    title.TextXAlignment = Enum.TextXAlignment.Left; title.Parent = header

    local closeBtn = Instance.new("TextButton")
    closeBtn.Size = UDim2.new(0, 22, 0, 22); closeBtn.Position = UDim2.new(1, -30, 0, 6)
    closeBtn.BackgroundColor3 = Color3.fromRGB(200, 40, 40); closeBtn.Text = "X"
    closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255); closeBtn.Font = Enum.Font.GothamBold; closeBtn.TextSize = 11
    closeBtn.Parent = header
    local cCorner = Instance.new("UICorner"); cCorner.CornerRadius = UDim.new(0, 4); cCorner.Parent = closeBtn
    closeBtn.MouseButton1Click:Connect(function() self:Unload() end)

    -- Tabs
    local tabBar = Instance.new("Frame")
    tabBar.Size = UDim2.new(1, -20, 0, 30); tabBar.Position = UDim2.new(0, 10, 0, 45)
    tabBar.BackgroundTransparency = 1; tabBar.Parent = self.Main

    local function createTab(text, xScale, posX)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0.5, -5, 1, 0); btn.Position = UDim2.new(xScale, posX, 0, 0)
        btn.BackgroundColor3 = Color3.fromRGB(25, 25, 30); btn.Text = text
        btn.TextColor3 = Color3.fromRGB(150, 150, 150); btn.Font = Enum.Font.GothamBold; btn.TextSize = 11
        btn.Parent = tabBar
        local cor = Instance.new("UICorner"); cor.CornerRadius = UDim.new(0, 5); cor.Parent = btn
        return btn
    end

    local statsTab = createTab("Stats", 0, 0)
    local atlasTab = createTab("Atlas Hub", 0.5, 5)

    -- Pages
    local pages = Instance.new("Frame")
    pages.Size = UDim2.new(1, -20, 1, -85); pages.Position = UDim2.new(0, 10, 0, 80)
    pages.BackgroundTransparency = 1; pages.Parent = self.Main

    -- Page 1: Stats
    self.statsPage = Instance.new("ScrollingFrame")
    self.statsPage.Size = UDim2.new(1, 0, 1, 0); self.statsPage.BackgroundTransparency = 1
    self.statsPage.ScrollBarThickness = 3; self.statsPage.CanvasSize = UDim2.new(0, 0, 0, 0)
    self.statsPage.Parent = pages

    self.sLayout = Instance.new("UIListLayout")
    self.sLayout.Padding = UDim.new(0, 5); self.sLayout.Parent = self.statsPage

    -- Page 2: Atlas Launcher
    self.atlasPage = Instance.new("Frame")
    self.atlasPage.Size = UDim2.new(1, 0, 1, 0); self.atlasPage.BackgroundTransparency = 1
    self.atlasPage.Visible = false; self.atlasPage.Parent = pages

    local atlasDesc = Instance.new("TextLabel")
    atlasDesc.Size = UDim2.new(1, 0, 0, 60); atlasDesc.Position = UDim2.new(0, 0, 0, 20)
    atlasDesc.BackgroundTransparency = 1; atlasDesc.Text = "Click the button below to fetch and load the Atlas Hub script."
    atlasDesc.TextColor3 = Color3.fromRGB(170, 170, 170); atlasDesc.Font = Enum.Font.Gotham; atlasDesc.TextSize = 12
    atlasDesc.TextWrapped = true; atlasDesc.TextYAlignment = Enum.TextYAlignment.Top; atlasDesc.Parent = self.atlasPage

    local loadBtn = Instance.new("TextButton")
    loadBtn.Size = UDim2.new(1, 0, 0, 45); loadBtn.Position = UDim2.new(0, 0, 0, 100)
    loadBtn.BackgroundColor3 = Color3.fromRGB(0, 130, 60); loadBtn.Text = "⚡ Load Atlas Hub"
    loadBtn.TextColor3 = Color3.fromRGB(255, 255, 255); loadBtn.Font = Enum.Font.GothamBold; loadBtn.TextSize = 14
    loadBtn.Parent = self.atlasPage
    local lCorner = Instance.new("UICorner"); lCorner.CornerRadius = UDim.new(0, 6); lCorner.Parent = loadBtn

    local statusLabel = Instance.new("TextLabel")
    statusLabel.Size = UDim2.new(1, 0, 0, 30); statusLabel.Position = UDim2.new(0, 0, 0, 155)
    statusLabel.BackgroundTransparency = 1; statusLabel.Text = ""
    statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200); statusLabel.Font = Enum.Font.Gotham; statusLabel.TextSize = 11
    statusLabel.Parent = self.atlasPage

    -- Atlas Load Logic
    local atlasURL = "https://raw.githubusercontent.com/Chris12089/atlasbss/main/script.lua"
    loadBtn.MouseButton1Click:Connect(function()
        loadBtn.Text = "Loading..."
        loadBtn.BackgroundColor3 = Color3.fromRGB(120, 80, 0)
        statusLabel.Text = "Fetching script..."

        task.spawn(function()
            local success, response = pcall(function()
                return game:HttpGet(atlasURL)
            end)

            if success and response and #response > 0 then
                statusLabel.Text = "Executing..."
                local execSuccess, err = pcall(function()
                    loadstring(response)()
                end)
                
                if execSuccess then
                    statusLabel.Text = "Atlas Hub loaded successfully."
                    loadBtn.Text = "✅ Loaded"
                    loadBtn.BackgroundColor3 = Color3.fromRGB(0, 100, 50)
                else
                    statusLabel.Text = "Execution error: " .. tostring(err)
                    loadBtn.Text = "⚡ Retry Load"
                    loadBtn.BackgroundColor3 = Color3.fromRGB(0, 130, 60)
                end
            else
                statusLabel.Text = "Fetch failed. Check network or executor HttpGet support."
                loadBtn.Text = "⚡ Retry Load"
                loadBtn.BackgroundColor3 = Color3.fromRGB(0, 130, 60)
            end
        end)
    end)

    -- Tab Switching
    statsTab.MouseButton1Click:Connect(function()
        self.statsPage.Visible = true; self.atlasPage.Visible = false
        statsTab.BackgroundColor3 = Color3.fromRGB(0, 115, 255); statsTab.TextColor3 = Color3.fromRGB(255, 255, 255)
        atlasTab.BackgroundColor3 = Color3.fromRGB(25, 25, 30); atlasTab.TextColor3 = Color3.fromRGB(150, 150, 150)
    end)

    atlasTab.MouseButton1Click:Connect(function()
        self.statsPage.Visible = false; self.atlasPage.Visible = true
        statsTab.BackgroundColor3 = Color3.fromRGB(25, 25, 30); statsTab.TextColor3 = Color3.fromRGB(150, 150, 150)
        atlasTab.BackgroundColor3 = Color3.fromRGB(0, 115, 255); atlasTab.TextColor3 = Color3.fromRGB(255, 255, 255)
    end)

    statsTab.BackgroundColor3 = Color3.fromRGB(0, 115, 255); statsTab.TextColor3 = Color3.fromRGB(255, 255, 255)
end

-- // DATA FETCHING //
function HoneyHub:GetHoney(player)
    local ls = player:FindFirstChild("leaderstats")
    if ls then
        local h = ls:FindFirstChild("Honey") or ls:FindFirstChild("HoneyValue")
        if h then return h.Value end
    end
    local pd = player:FindFirstChild("PlayerData") or player:FindFirstChild("Stats")
    if pd then
        local h = pd:FindFirstChild("Honey") or pd:FindFirstChild("HoneyValue")
        if h then return h.Value end
    end
    if player.Character then
        local charStats = player.Character:FindFirstChild("Stats") or player.Character:FindFirstChild("Honey")
        if charStats then
            if charStats:IsA("ValueBase") then return charStats.Value end
            local h = charStats:FindFirstChild("Honey") or charStats:FindFirstChild("HoneyValue")
            if h then return h.Value end
        end
        for _, v in pairs(player.Character:GetDescendants()) do
            if v:IsA("ValueBase") and v.Name:lower():find("honey") then return v.Value end
        end
    end
    for _, v in pairs(player:GetDescendants()) do
        if v:IsA("ValueBase") and v.Name:lower():find("honey") then return v.Value end
    end
    return nil
end

-- // UPDATE UI //
function HoneyHub:UpdateStats()
    if self.isUnloaded then return end
    local now = tick()
    local players = Players:GetPlayers()
    if not table.find(players, LocalPlayer) then table.insert(players, LocalPlayer) end

    for _, p in ipairs(players) do
        local rawHoney = self:GetHoney(p)
        local numHoney = parseHoney(rawHoney)
        
        if not self.playerLabels[p] then
            local label = Instance.new("TextLabel")
            label.Size = UDim2.new(1, 0, 0, 40)
            label.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
            label.TextColor3 = Color3.fromRGB(255, 255, 255); label.Font = Enum.Font.Gotham
            label.TextSize = 12; label.TextXAlignment = Enum.TextXAlignment.Left; label.RichText = true
            label.Parent = self.statsPage
            local cor = Instance.new("UICorner"); cor.CornerRadius = UDim.new(0, 6); cor.Parent = label

            self.playerLabels[p] = label
            self.playerData[p] = { lastVal = numHoney, lastTime = now, hph = 0 }
        end

        local label = self.playerLabels[p]
        local data = self.playerData[p]

        if rawHoney then
            -- Calculate HPH every 5 seconds (EMA smoothing)
            if data and now - data.lastTime >= 5 then
                local timeDiff = now - data.lastTime
                local valDiff = numHoney - data.lastVal
                local rawRate = (valDiff / timeDiff) * 3600
                data.hph = (rawRate * 0.4) + (data.hph * 0.6)
                data.lastVal = numHoney
                data.lastTime = now
            end

            local displayTotal = formatNum(numHoney)
            local nameStr = (p == LocalPlayer) and "👑 YOU" or p.Name
            local text = "  <b>" .. nameStr .. "</b>  |  " .. displayTotal .. " 🍯"

            if data then
                if data.hph > 0 then
                    text = text .. "  |  <font color='#00FF7F'>+" .. formatNum(data.hph) .. "/hr</font>"
                elseif data.hph < 0 then
                    text = text .. "  |  <font color='#FF6B6B'>" .. formatNum(data.hph) .. "/hr</font>"
                else
                    text = text .. "  |  <font color='#888888'>0/hr</font>"
                end
            end
            label.Text = text
            label.Visible = true
        else
            label.Text = "  <b>" .. p.Name .. "</b>  |  <font color='#888888'>Data Hidden</font>"
            label.Visible = true
        end
    end

    -- Cleanup disconnected players
    for p, label in pairs(self.playerLabels) do
        if not p.Parent then
            label:Destroy()
            self.playerLabels[p] = nil
            self.playerData[p] = nil
        end
    end
    self.statsPage.CanvasSize = UDim2.new(0, 0, 0, self.sLayout.AbsoluteContentSize.Y + 10)
end

function HoneyHub:StartLoop()
    self.connHeartbeat = RunService.Heartbeat:Connect(function()
        if tick() - self.lastUpdate < 1 then return end
        self.lastUpdate = tick()
        self:UpdateStats()
    end)
    table.insert(self.connections, self.connHeartbeat)

    -- Right Shift Toggle
    self.connInput = UserInputService.InputBegan:Connect(function(input, gpe)
        if gpe then return end
        if input.KeyCode == Enum.KeyCode.RightShift then
            self.isVisible = not self.isVisible
            self.Main.Visible = self.isVisible
        end
    end)
    table.insert(self.connections, self.connInput)
end

function HoneyHub:Unload()
    if self.isUnloaded then return end
    self.isUnloaded = true
    for _, conn in ipairs(self.connections) do if conn then conn:Disconnect() end end
    if self.ScreenGui then self.ScreenGui:Destroy() end
    self.playerLabels = {}
    self.playerData = {}
end

-- Initialize
local app = HoneyHub.new()

function unload()
    if app then app:Unload(); app = nil end
end
