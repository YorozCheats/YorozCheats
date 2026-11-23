-- [[ YorozLua - Rivals Hub (Full PC + Mobile Support | Clean Config List + Starter Pack Cfg + Fixed CFG Load + RMB Keybind + Smooth Drag + CFG Animations Save) ]] --

local safeCloneRef = (typeof(cloneref) == "function") and cloneref or function(obj) return obj end
local env = (typeof(getgenv) == "function") and getgenv() or _G

local repS = safeCloneRef(game:GetService("ReplicatedStorage"))
local plrs = safeCloneRef(game:GetService("Players"))
local runS = safeCloneRef(game:GetService("RunService"))
local ws = safeCloneRef(game:GetService("Workspace"))
local HttpService = safeCloneRef(game:GetService("HttpService"))
local UserInputService = safeCloneRef(game:GetService("UserInputService"))
local CoreGui = safeCloneRef(game:GetService("CoreGui"))

local lplr = plrs.LocalPlayer
if not lplr then
    plrs:GetPropertyChangedSignal("LocalPlayer"):Wait()
    lplr = plrs.LocalPlayer
end

-- ==================== SYSTEM KONFIGURACJI (USER CFG + STARTER PACK CFG) ====================
local CFG_DIR = "yorozlua/rivals/cfgs"
local selectedConfigName = ""
local selectedStarterPackName = "Rage StarterPack"
local isSelectedFromStarterPack = false
local selectedAnimId = nil
env.MemoryConfigs = env.MemoryConfigs or {}
env.MemoryConfigs["settings"] = nil
env.MemoryConfigs["RageCfg"] = nil

pcall(function()
    if typeof(delfile) == "function" and typeof(isfile) == "function" then
        for _, legacyPath in ipairs({
            CFG_DIR .. "/settings.json",
            CFG_DIR .. "/RageCfg.json",
        }) do
            if isfile(legacyPath) then
                delfile(legacyPath)
            end
        end
    end
end)

env.Config = env.Config or {
    Enabled = false,
    TriggerbotEnabled = false,
    UndergroundEnabled = false,
    RagebotEnabled = false,
    RagebotStatusEnabled = false,
    StatusFont = "GothamBold",
    VoidspamEnabled = false,
    AntiAimEnabled = false,
    AntiAimMode = "Right 90°",
    ThirdPersonEnabled = false,
    ChinaHatEnabled = false,
    TimeInVoid = 0.5,
    RagebotAttackTime = 0.25,
    VoidNegY = -10000000000000,
    VoidPosY = 100000000000,
    FireRate = 0.0005,
    WeaponSlot = "Primary",
    EmoteID = 83194012641579,
    SavedAnimations = {},
    StopOnMove = false,
    FadeIn = 0.1,
    FadeOut = 0.1,
    Weight = 1,
    Speed = 1,
    AllowInvisible = true,
    RandomTeleport = true,
    MinTeleportRadius = 3,
    MaxTeleportRadius = 8,
    HeightOffsetMin = -1,
    HeightOffsetMax = 3,
    BehindDistance = 5,
    DeathDropThreshold = -5.5,
    MinBoundsY = 0,
    MaxBoundsY = 200,
    MaxDistanceFromTarget = math.huge,
    Keybinds = {},
}

if env.Config.RagebotAttackTime == nil then
    env.Config.RagebotAttackTime = 0.25
end
if env.Config.ChinaHatEnabled == nil then
    env.Config.ChinaHatEnabled = false
end
if type(env.Config.SavedAnimations) ~= "table" then
    env.Config.SavedAnimations = {}
end
env.Config.MaxDistanceFromTarget = math.huge
env.Config.Keybinds = env.Config.Keybinds or {}

env.ChinaHatSettings = env.ChinaHatSettings or {
    enabled = env.Config.ChinaHatEnabled,
    hatColor = Color3.fromRGB(255, 105, 180),
}

local StarterPackConfigs = {
    ["Rage StarterPack"] = {
        Enabled = true,
        RagebotEnabled = true,
        RagebotStatusEnabled = true,
        VoidspamEnabled = false,
        AntiAimEnabled = true,
        AntiAimMode = "Right 90°",
        UndergroundEnabled = false,
        TriggerbotEnabled = false,
        WeaponSlot = "Primary",
        RagebotAttackTime = 0.25,
        TimeInVoid = 0.5,
        MaxDistanceFromTarget = "INF",
    },
}

local starterPackOrder = {
    "Rage StarterPack",
}

local underRef, thirdPersonRef, voidspamRef, statusRef, aaRef, chinaRef, triggersRef, rageRef
local currentRageTargetName = nil
local currentPhaseText = "IDLE"
local aaJitterFlip = false
local toggleRegistry = {}
local waitingKeybindFor = nil
local keybindPopup = nil
local refreshAnimationListUI = nil
local animStatusLabel = nil
local selectedCfgStatus = nil

local function setAnimStatus(msg, isError)
    if animStatusLabel then
        animStatusLabel.Text = msg
        animStatusLabel.TextColor3 = isError and Color3.fromRGB(255, 110, 110) or Color3.fromRGB(0, 220, 255)
    end
end

local function sanitizeCfgName(rawName)
    local cleaned = tostring(rawName or ""):gsub("%.json$", ""):gsub("[^%w_%-]", "")
    return cleaned
end

local function getCfgFilePath(cfgName)
    return CFG_DIR .. "/" .. sanitizeCfgName(cfgName) .. ".json"
end

local function ensureCfgFolders()
    pcall(function()
        if typeof(isfolder) == "function" and typeof(makefolder) == "function" then
            if not isfolder("yorozlua") then makefolder("yorozlua") end
            if not isfolder("yorozlua/rivals") then makefolder("yorozlua/rivals") end
            if not isfolder(CFG_DIR) then makefolder(CFG_DIR) end
        end
    end)
end

local function normalizeAnimList(rawList)
    local out = {}
    local seen = {}
    if type(rawList) == "table" then
        for _, v in ipairs(rawList) do
            local num = math.floor(tonumber(v) or 0)
            if num > 0 and not seen[num] then
                seen[num] = true
                table.insert(out, num)
            end
        end
    end
    return out
end

local function deepCopyTable(tbl)
    if type(tbl) ~= "table" then return tbl end
    local copy = {}
    for k, v in pairs(tbl) do
        copy[k] = deepCopyTable(v)
    end
    return copy
end

local function buildSerializableConfig()
    local copy = {}
    for k, v in pairs(env.Config) do
        if k == "MaxDistanceFromTarget" then
            copy[k] = "INF"
        elseif k == "SavedAnimations" then
            copy[k] = normalizeAnimList(v)
        elseif type(v) == "table" then
            copy[k] = deepCopyTable(v)
        else
            copy[k] = v
        end
    end
    copy.ChinaHatEnabled = env.ChinaHatSettings.enabled
    copy.RagebotEnabled = env.Config.RagebotEnabled and true or false
    copy.Enabled = (env.Config.RagebotEnabled or env.Config.Enabled) and true or false
    return copy
end

local function saveConfig(cfgName)
    local name = sanitizeCfgName(cfgName or selectedConfigName)
    if name == "" then return false end
    selectedConfigName = name
    isSelectedFromStarterPack = false
    env.Config.SavedAnimations = normalizeAnimList(env.Config.SavedAnimations)

    local payload = buildSerializableConfig()
    local okJson, json = pcall(function()
        return HttpService:JSONEncode(payload)
    end)
    if not okJson or not json then return false end

    env.MemoryConfigs[name] = json

    pcall(function()
        if typeof(writefile) ~= "function" then return end
        ensureCfgFolders()
        writefile(getCfgFilePath(name), json)
    end)
    return true
end

local function saveAnimationIdToCfg(animId)
    local num = math.floor(tonumber(animId) or 0)
    if num <= 0 then return false end

    env.Config.SavedAnimations = normalizeAnimList(env.Config.SavedAnimations)
    local exists = false
    for _, existing in ipairs(env.Config.SavedAnimations) do
        if existing == num then
            exists = true
            break
        end
    end
    if not exists then
        table.insert(env.Config.SavedAnimations, num)
    end

    selectedAnimId = num
    env.Config.EmoteID = num

    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
        if selectedCfgStatus then
            selectedCfgStatus.Text = "Zapisano ID " .. tostring(num) .. " w CFG: " .. selectedConfigName
        end
    end

    if refreshAnimationListUI then
        refreshAnimationListUI()
    end
    return true
end

local function removeAnimationIdFromCfg(animId)
    local num = math.floor(tonumber(animId) or 0)
    if num <= 0 then return end

    local updated = {}
    for _, existing in ipairs(normalizeAnimList(env.Config.SavedAnimations)) do
        if existing ~= num then
            table.insert(updated, existing)
        end
    end
    env.Config.SavedAnimations = updated
    if selectedAnimId == num then
        selectedAnimId = updated[1]
    end

    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end

    if refreshAnimationListUI then
        refreshAnimationListUI()
    end
end

local function listAllConfigs()
    local found = {}
    local seen = {}

    for memName, _ in pairs(env.MemoryConfigs) do
        local clean = sanitizeCfgName(memName)
        if clean ~= "" and not seen[clean] then
            seen[clean] = true
            table.insert(found, clean)
        end
    end

    pcall(function()
        if typeof(listfiles) == "function" then
            ensureCfgFolders()
            local files = listfiles(CFG_DIR)
            for _, fullPath in ipairs(files) do
                local fileName = tostring(fullPath):match("([^/\\]+)$") or ""
                if fileName:lower():sub(-5) == ".json" then
                    local clean = sanitizeCfgName(fileName:sub(1, -6))
                    if clean ~= "" and not seen[clean] then
                        seen[clean] = true
                        table.insert(found, clean)
                    end
                end
            end
        end
    end)

    table.sort(found)
    return found
end

local function deleteConfig(cfgName)
    local name = sanitizeCfgName(cfgName)
    if name == "" then return end
    env.MemoryConfigs[name] = nil
    pcall(function()
        if typeof(delfile) == "function" and typeof(isfile) == "function" then
            local path = getCfgFilePath(name)
            if isfile(path) then
                delfile(path)
            end
        end
    end)
end

-- Funkcja China Hat
local function applyChinaHat(state)
    local boolState = state and true or false
    env.ChinaHatSettings.enabled = boolState
    env.Config.ChinaHatEnabled = boolState
    pcall(function()
        local character = lplr.Character
        if not character then return end
        if not boolState then
            local existingHat = character:FindFirstChild("ChinaHatPart")
            if existingHat then existingHat:Destroy() end
        else
            local head = character:FindFirstChild("Head")
            if head and not character:FindFirstChild("ChinaHatPart") then
                local Cone = Instance.new("Part")
                Cone.Name = "ChinaHatPart"
                Cone.Size = Vector3.new(1, 1, 1)
                Cone.Material = Enum.Material.Neon
                Cone.Transparency = 0.2
                Cone.CanCollide = false
                Cone.Color = env.ChinaHatSettings.hatColor

                local Mesh = Instance.new("SpecialMesh")
                Mesh.MeshType = Enum.MeshType.FileMesh
                Mesh.MeshId = "rbxassetid://1033714"
                Mesh.Scale = Vector3.new(1.7, 1.1, 1.7)
                Mesh.Parent = Cone

                local Weld = Instance.new("Weld")
                Weld.Part0 = head
                Weld.Part1 = Cone
                Weld.C0 = CFrame.new(0, 0.9, 0)
                Weld.Parent = Cone

                Cone.Parent = character
            end
        end
    end)
end

-- Funkcja Third Person (widok zza pleców postaci - PC i Mobile)
local function applyThirdPerson(state)
    pcall(function()
        if state then
            lplr.CameraMode = Enum.CameraMode.Classic
            lplr.CameraMinZoomDistance = 8
            lplr.CameraMaxZoomDistance = 12
            local cam = ws.CurrentCamera
            local char = lplr.Character
            local root = char and char:FindFirstChild("HumanoidRootPart")
            if cam and root then
                cam.CameraType = Enum.CameraType.Custom
                cam.CFrame = CFrame.lookAt(
                    root.Position - root.CFrame.LookVector * 10 + Vector3.new(0, 3, 0),
                    root.Position + Vector3.new(0, 1.5, 0)
                )
            end
        else
            lplr.CameraMinZoomDistance = 0.5
            lplr.CameraMaxZoomDistance = 400
            local cam = ws.CurrentCamera
            if cam then
                cam.CameraType = Enum.CameraType.Custom
            end
        end
    end)
end

runS.RenderStepped:Connect(function()
    if env.Config.ThirdPersonEnabled then
        pcall(function()
            if lplr.CameraMode ~= Enum.CameraMode.Classic then
                lplr.CameraMode = Enum.CameraMode.Classic
            end
            if lplr.CameraMaxZoomDistance < 8 then
                lplr.CameraMinZoomDistance = 8
                lplr.CameraMaxZoomDistance = 12
            end
        end)
    end
end)

-- Funkcja do odtwarzania animacji po ID + zapis w CFG
local activeAnimationTrack = nil
local disabledAnimateScript = nil

local function stopCustomEmote()
    pcall(function()
        if activeAnimationTrack then
            activeAnimationTrack:Stop(0.1)
            activeAnimationTrack:Destroy()
            activeAnimationTrack = nil
        end
        if disabledAnimateScript and disabledAnimateScript.Parent then
            disabledAnimateScript.Disabled = false
        end
        disabledAnimateScript = nil
    end)
    setAnimStatus("Animacja zatrzymana", false)
end

local function playCustomEmote(animId)
    local rawStr = tostring(animId or ""):match("%d+")
    local numId = tonumber(rawStr)
    if not numId or numId <= 0 then
        setAnimStatus("Wpisz poprawne numeryczne ID!", true)
        return false
    end

    numId = math.floor(numId)
    saveAnimationIdToCfg(numId)

    local character = lplr.Character
    if not character then
        setAnimStatus("Zapisano ID " .. tostring(numId) .. " (brak postaci)", false)
        return false
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if not humanoid then
        setAnimStatus("Zapisano ID " .. tostring(numId) .. " (brak Humanoida)", false)
        return false
    end

    local ok = pcall(function()
        if activeAnimationTrack then
            activeAnimationTrack:Stop(0.05)
            activeAnimationTrack:Destroy()
            activeAnimationTrack = nil
        end

        local animateScript = character:FindFirstChild("Animate")
        if animateScript and animateScript:IsA("LocalScript") and not animateScript.Disabled then
            disabledAnimateScript = animateScript
            animateScript.Disabled = true
        end

        for _, track in ipairs(humanoid:GetPlayingAnimationTracks()) do
            pcall(function() track:Stop(0.05) end)
        end

        local animator = humanoid:FindFirstChildOfClass("Animator")
        if not animator then
            animator = Instance.new("Animator")
            animator.Parent = humanoid
        end

        local anim = Instance.new("Animation")
        anim.AnimationId = "rbxassetid://" .. tostring(numId)

        local track = animator:LoadAnimation(anim)
        track.Priority = Enum.AnimationPriority.Action4
        track.Looped = true
        track:Play(0.1, 1, 1)
        activeAnimationTrack = track
    end)

    if ok and activeAnimationTrack then
        setAnimStatus("ID " .. tostring(numId) .. " zapisane i odtwarzane", false)
        return true
    else
        setAnimStatus("ID " .. tostring(numId) .. " zapisane (błąd odtwarzania)", true)
        return false
    end
end

-- Funkcja zarządzająca niewidzialnością postaci przy Ragebocie
local function setCharacterInvisible(state)
    pcall(function()
        local char = lplr.Character
        if not char then return end
        for _, obj in ipairs(char:GetDescendants()) do
            if obj:IsA("BasePart") or obj:IsA("Decal") then
                if obj.Name ~= "HumanoidRootPart" and obj.Name ~= "ChinaHatPart" then
                    obj.Transparency = state and 1 or 0
                end
            end
        end
    end)
end

local function getAntiAimAngle()
    local mode = env.Config.AntiAimMode
    if mode == "Left 90°" then
        return math.rad(-90)
    elseif mode == "Jitter 90°" then
        aaJitterFlip = not aaJitterFlip
        return math.rad(aaJitterFlip and 90 or -90)
    else
        return math.rad(90)
    end
end

local util, enum, FighterController, SpectateController
pcall(function()
    local modulesFolder = repS:FindFirstChild("Modules")
    if modulesFolder then
        if modulesFolder:FindFirstChild("Utility") then
            util = require(modulesFolder.Utility)
        end
        if modulesFolder:FindFirstChild("EnumLibrary") then
            enum = require(modulesFolder.EnumLibrary)
        end
    end

    local playerScripts = lplr:FindFirstChild("PlayerScripts")
    local controllersFolder = playerScripts and playerScripts:FindFirstChild("Controllers")
    if controllersFolder then
        if controllersFolder:FindFirstChild("FighterController") then
            FighterController = require(controllersFolder.FighterController)
        end
        if controllersFolder:FindFirstChild("SpectateController") then
            SpectateController = require(controllersFolder.SpectateController)
        end
    end
end)

local slots = { Primary = 1, Secondary = 2, Melee = 3 }
local function getSlotNumber()
    return slots[env.Config.WeaponSlot] or 1
end

-- Stabilny drag dla PC (Mouse) i Mobile (Touch) bez uciekania w górę
local function makeDraggable(dragHandle, targetFrame)
    local dragging = false
    local activeInput = nil
    local dragStartPos = nil
    local startPos = nil

    dragHandle.Active = true

    dragHandle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            activeInput = input
            dragStartPos = Vector2.new(input.Position.X, input.Position.Y)

            if targetFrame.AnchorPoint ~= Vector2.zero then
                local absPos = targetFrame.AbsolutePosition
                targetFrame.AnchorPoint = Vector2.zero
                targetFrame.Position = UDim2.new(0, absPos.X, 0, absPos.Y)
            end

            startPos = targetFrame.Position
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and input == activeInput and dragStartPos and startPos then
            if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
                local currentPos = Vector2.new(input.Position.X, input.Position.Y)
                local delta = currentPos - dragStartPos
                targetFrame.Position = UDim2.new(
                    startPos.X.Scale,
                    startPos.X.Offset + delta.X,
                    startPos.Y.Scale,
                    startPos.Y.Offset + delta.Y
                )
            end
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input == activeInput then
            dragging = false
            activeInput = nil
        end
    end)
end

-- ==================== TWORZENIE GUI (PC + MOBILE) ====================
local function getGuiParent()
    local target = nil
    pcall(function()
        if typeof(gethui) == "function" then
            target = gethui()
        end
    end)
    if not target then
        pcall(function()
            target = CoreGui
        end)
    end
    if not target then
        target = lplr:FindFirstChildOfClass("PlayerGui") or lplr:WaitForChild("PlayerGui", 10)
    end
    return target
end

local guiParent = getGuiParent()

local function cleanupOldGui(container)
    if not container then return end
    for _, name in ipairs({ "SmallVoidGui", "YorozKeyUI", "YorozLuaUI" }) do
        local old = container:FindFirstChild(name)
        if old then
            pcall(function() old:Destroy() end)
        end
    end
end

cleanupOldGui(guiParent)
pcall(function()
    local pg = lplr:FindFirstChildOfClass("PlayerGui")
    if pg and pg ~= guiParent then
        cleanupOldGui(pg)
    end
end)

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "YorozLuaUI"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.DisplayOrder = 9999
screenGui.Parent = guiParent

-- Napis statusu Ragebota na ekranie (środek, trochę niżej)
local statusLabel = Instance.new("TextLabel")
statusLabel.Name = "RagebotStatusLabel"
statusLabel.Size = UDim2.new(0, 480, 0, 34)
statusLabel.AnchorPoint = Vector2.new(0.5, 0.5)
statusLabel.Position = UDim2.new(0.5, 0, 0.64, 0)
statusLabel.BackgroundTransparency = 1
statusLabel.TextColor3 = Color3.fromRGB(0, 220, 255)
statusLabel.TextStrokeColor3 = Color3.fromRGB(10, 10, 14)
statusLabel.TextStrokeTransparency = 0.25
statusLabel.Font = Enum.Font[env.Config.StatusFont] or Enum.Font.GothamBold
statusLabel.TextSize = 18
statusLabel.Text = ""
statusLabel.Visible = false
statusLabel.ZIndex = 200
statusLabel.Parent = screenGui

local fontList = {
    "GothamBold",
    "GothamBlack",
    "Code",
    "Arcade",
    "SciFi",
    "RobotoMono",
}
local currentFontIndex = table.find(fontList, env.Config.StatusFont) or 1

local function applyStatusFont(fontName)
    local chosenFont = Enum.Font[fontName] or Enum.Font.GothamBold
    env.Config.StatusFont = chosenFont.Name
    statusLabel.Font = chosenFont
end

local function updateRagebotStatusHUD()
    local shouldShow = env.Config.RagebotEnabled and env.Config.RagebotStatusEnabled
    statusLabel.Visible = shouldShow
    if not shouldShow then return end

    if currentRageTargetName and currentRageTargetName ~= "" then
        statusLabel.Text = "Ragebot: attacking " .. currentRageTargetName .. " [" .. currentPhaseText .. "]"
    else
        statusLabel.Text = "Ragebot: searching target [" .. currentPhaseText .. "]"
    end
end

local toggleBtn = Instance.new("TextButton")
toggleBtn.Name = "ToggleMenuButton"
toggleBtn.Size = UDim2.new(0, 84, 0, 44)
toggleBtn.Position = UDim2.new(0.5, -42, 0, 24)
toggleBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
toggleBtn.BorderColor3 = Color3.fromRGB(60, 60, 70)
toggleBtn.TextColor3 = Color3.fromRGB(0, 220, 255)
toggleBtn.Text = "Menu"
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.TextSize = 14
toggleBtn.ZIndex = 999
toggleBtn.Parent = screenGui

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 10)
toggleCorner.Parent = toggleBtn

local toggleStroke = Instance.new("UIStroke")
toggleStroke.Color = Color3.fromRGB(0, 220, 255)
toggleStroke.Transparency = 0.5
toggleStroke.Parent = toggleBtn

-- Mobilny / pływający szybki przycisk dla zbindanej opcji
local mobileQuickBtn = Instance.new("TextButton")
mobileQuickBtn.Name = "MobileQuickBindBtn"
mobileQuickBtn.Size = UDim2.new(0, 110, 0, 38)
mobileQuickBtn.Position = UDim2.new(0.82, 0, 0.25, 0)
mobileQuickBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
mobileQuickBtn.TextColor3 = Color3.fromRGB(0, 220, 255)
mobileQuickBtn.Text = "Quick: None"
mobileQuickBtn.Font = Enum.Font.GothamBold
mobileQuickBtn.TextSize = 12
mobileQuickBtn.Visible = false
mobileQuickBtn.Active = true
mobileQuickBtn.ZIndex = 998
mobileQuickBtn.Parent = screenGui

local mqCorner = Instance.new("UICorner")
mqCorner.CornerRadius = UDim.new(0, 8)
mqCorner.Parent = mobileQuickBtn

local mqStroke = Instance.new("UIStroke")
mqStroke.Color = Color3.fromRGB(0, 220, 255)
mqStroke.Transparency = 0.45
mqStroke.Parent = mobileQuickBtn

makeDraggable(mobileQuickBtn, mobileQuickBtn)

local quickBoundOptionKey = nil

local function refreshMobileQuickButton()
    if not quickBoundOptionKey or not toggleRegistry[quickBoundOptionKey] then
        mobileQuickBtn.Visible = false
        return
    end
    local reg = toggleRegistry[quickBoundOptionKey]
    local entry = env.Config.Keybinds[quickBoundOptionKey]
    local mode = entry and entry.Mode or "Toggle"
    mobileQuickBtn.Visible = true
    mobileQuickBtn.Text = reg.Label .. " (" .. string.sub(mode, 1, 1) .. ")"
    if reg.GetState() then
        mobileQuickBtn.BackgroundColor3 = Color3.fromRGB(0, 140, 175)
        mobileQuickBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    else
        mobileQuickBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
        mobileQuickBtn.TextColor3 = Color3.fromRGB(0, 220, 255)
    end
end

mobileQuickBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        if not quickBoundOptionKey then return end
        local reg = toggleRegistry[quickBoundOptionKey]
        local entry = env.Config.Keybinds[quickBoundOptionKey]
        if not reg or not entry then return end
        local mode = entry.Mode or "Toggle"
        if mode == "Toggle" then
            reg.SetState(not reg.GetState())
            if not isSelectedFromStarterPack and selectedConfigName ~= "" then
                saveConfig(selectedConfigName)
            end
        elseif mode == "Hold" or mode == "Always" then
            reg.SetState(true)
        end
        refreshMobileQuickButton()
    end
end)

mobileQuickBtn.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        if not quickBoundOptionKey then return end
        local reg = toggleRegistry[quickBoundOptionKey]
        local entry = env.Config.Keybinds[quickBoundOptionKey]
        if reg and entry and (entry.Mode or "Toggle") == "Hold" then
            reg.SetState(false)
            refreshMobileQuickButton()
        end
    end
end)

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0.92, 0, 0.78, 0)
mainFrame.Position = UDim2.new(0.5, 0, 0.52, 0)
mainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
mainFrame.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
mainFrame.BorderSizePixel = 0
mainFrame.Visible = true
mainFrame.Active = true
mainFrame.ZIndex = 100
mainFrame.Parent = screenGui

local mainSizeConstraint = Instance.new("UISizeConstraint")
mainSizeConstraint.MinSize = Vector2.new(320, 230)
mainSizeConstraint.MaxSize = Vector2.new(520, 355)
mainSizeConstraint.Parent = mainFrame

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 10)
mainCorner.Parent = mainFrame

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(45, 45, 55)
mainStroke.Thickness = 1.5
mainStroke.Parent = mainFrame

local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 38)
topBar.BackgroundColor3 = Color3.fromRGB(24, 24, 30)
topBar.BorderSizePixel = 0
topBar.Active = true
topBar.ZIndex = 105
topBar.Parent = mainFrame

makeDraggable(topBar, mainFrame)

local titleText = Instance.new("TextLabel")
titleText.Size = UDim2.new(1, -50, 1, 0)
titleText.Position = UDim2.new(0, 14, 0, 0)
titleText.BackgroundTransparency = 1
titleText.TextColor3 = Color3.fromRGB(255, 255, 255)
titleText.Text = "YorozLua Hub | Rivals"
titleText.Font = Enum.Font.GothamBold
titleText.TextSize = 14
titleText.TextTruncate = Enum.TextTruncate.AtEnd
titleText.TextXAlignment = Enum.TextXAlignment.Left
titleText.ZIndex = 106
titleText.Parent = topBar

local closeButton = Instance.new("TextButton")
closeButton.Size = UDim2.new(0, 35, 0, 35)
closeButton.Position = UDim2.new(1, -38, 0, 2)
closeButton.BackgroundTransparency = 1
closeButton.TextColor3 = Color3.fromRGB(180, 180, 180)
closeButton.Text = "✕"
closeButton.Font = Enum.Font.GothamBold
closeButton.TextSize = 14
closeButton.ZIndex = 107
closeButton.Parent = topBar

closeButton.MouseButton1Click:Connect(function() mainFrame.Visible = false end)
toggleBtn.MouseButton1Click:Connect(function() mainFrame.Visible = not mainFrame.Visible end)

-- ==================== SYSTEM KEYBINDÓW (RMB + HOLD / TOGGLE / ALWAYS) ====================
local function ensureBindEntry(optionKey)
    if not env.Config.Keybinds then
        env.Config.Keybinds = {}
    end
    if not env.Config.Keybinds[optionKey] then
        env.Config.Keybinds[optionKey] = {
            Key = "None",
            Mode = "Toggle",
        }
    end
    return env.Config.Keybinds[optionKey]
end

local bindModes = {"Toggle", "Hold", "Always"}

keybindPopup = Instance.new("Frame")
keybindPopup.Name = "KeybindPopup"
keybindPopup.Size = UDim2.new(0, 246, 0, 174)
keybindPopup.Position = UDim2.new(0.5, -123, 0.5, -87)
keybindPopup.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
keybindPopup.BorderSizePixel = 0
keybindPopup.Visible = false
keybindPopup.Active = true
keybindPopup.ZIndex = 500
keybindPopup.Parent = screenGui

local kpCorner = Instance.new("UICorner")
kpCorner.CornerRadius = UDim.new(0, 8)
kpCorner.Parent = keybindPopup

local kpStroke = Instance.new("UIStroke")
kpStroke.Color = Color3.fromRGB(0, 220, 255)
kpStroke.Thickness = 1.2
kpStroke.Parent = keybindPopup

local kpTitleBar = Instance.new("Frame")
kpTitleBar.Size = UDim2.new(1, 0, 0, 30)
kpTitleBar.BackgroundTransparency = 1
kpTitleBar.Active = true
kpTitleBar.ZIndex = 501
kpTitleBar.Parent = keybindPopup
makeDraggable(kpTitleBar, keybindPopup)

local kpTitle = Instance.new("TextLabel")
kpTitle.Size = UDim2.new(1, -30, 1, 0)
kpTitle.Position = UDim2.new(0, 10, 0, 0)
kpTitle.BackgroundTransparency = 1
kpTitle.Text = "Keybind: Option"
kpTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
kpTitle.Font = Enum.Font.GothamBold
kpTitle.TextSize = 12
kpTitle.TextXAlignment = Enum.TextXAlignment.Left
kpTitle.ZIndex = 502
kpTitle.Parent = kpTitleBar

local kpClose = Instance.new("TextButton")
kpClose.Size = UDim2.new(0, 26, 0, 26)
kpClose.Position = UDim2.new(1, -28, 0, 2)
kpClose.BackgroundTransparency = 1
kpClose.Text = "✕"
kpClose.TextColor3 = Color3.fromRGB(180, 180, 180)
kpClose.Font = Enum.Font.GothamBold
kpClose.TextSize = 12
kpClose.ZIndex = 502
kpClose.Parent = kpTitleBar

local kpKeyBtn = Instance.new("TextButton")
kpKeyBtn.Size = UDim2.new(1, -20, 0, 30)
kpKeyBtn.Position = UDim2.new(0, 10, 0, 34)
kpKeyBtn.BackgroundColor3 = Color3.fromRGB(32, 32, 42)
kpKeyBtn.Text = "Key: None (PC Keyboard)"
kpKeyBtn.TextColor3 = Color3.fromRGB(0, 220, 255)
kpKeyBtn.Font = Enum.Font.GothamBold
kpKeyBtn.TextSize = 12
kpKeyBtn.ZIndex = 501
kpKeyBtn.Parent = keybindPopup

local kpKeyCorner = Instance.new("UICorner")
kpKeyCorner.CornerRadius = UDim.new(0, 6)
kpKeyCorner.Parent = kpKeyBtn

local kpModeBtn = Instance.new("TextButton")
kpModeBtn.Size = UDim2.new(1, -20, 0, 30)
kpModeBtn.Position = UDim2.new(0, 10, 0, 70)
kpModeBtn.BackgroundColor3 = Color3.fromRGB(32, 32, 42)
kpModeBtn.Text = "Mode: Toggle"
kpModeBtn.TextColor3 = Color3.fromRGB(220, 220, 230)
kpModeBtn.Font = Enum.Font.GothamBold
kpModeBtn.TextSize = 12
kpModeBtn.ZIndex = 501
kpModeBtn.Parent = keybindPopup

local kpModeCorner = Instance.new("UICorner")
kpModeCorner.CornerRadius = UDim.new(0, 6)
kpModeCorner.Parent = kpModeBtn

local kpMobileBtn = Instance.new("TextButton")
kpMobileBtn.Size = UDim2.new(1, -20, 0, 30)
kpMobileBtn.Position = UDim2.new(0, 10, 0, 106)
kpMobileBtn.BackgroundColor3 = Color3.fromRGB(28, 36, 46)
kpMobileBtn.Text = "📱 Pin Mobile Quick Button"
kpMobileBtn.TextColor3 = Color3.fromRGB(0, 220, 255)
kpMobileBtn.Font = Enum.Font.GothamBold
kpMobileBtn.TextSize = 11
kpMobileBtn.ZIndex = 501
kpMobileBtn.Parent = keybindPopup

local kpMobCorner = Instance.new("UICorner")
kpMobCorner.CornerRadius = UDim.new(0, 6)
kpMobCorner.Parent = kpMobileBtn

local kpClearBtn = Instance.new("TextButton")
kpClearBtn.Size = UDim2.new(1, -20, 0, 24)
kpClearBtn.Position = UDim2.new(0, 10, 0, 142)
kpClearBtn.BackgroundTransparency = 1
kpClearBtn.Text = "Clear Keybind (Esc)"
kpClearBtn.TextColor3 = Color3.fromRGB(150, 150, 165)
kpClearBtn.Font = Enum.Font.GothamMedium
kpClearBtn.TextSize = 11
kpClearBtn.ZIndex = 501
kpClearBtn.Parent = keybindPopup

local activePopupOptionKey = nil

local function refreshKeybindPopup()
    if not activePopupOptionKey then return end
    local entry = ensureBindEntry(activePopupOptionKey)
    local reg = toggleRegistry[activePopupOptionKey]
    kpTitle.Text = "Bind: " .. (reg and reg.Label or activePopupOptionKey)
    if waitingKeybindFor == activePopupOptionKey then
        kpKeyBtn.Text = "Press any key..."
    else
        kpKeyBtn.Text = "Key: " .. tostring(entry.Key or "None")
    end
    kpModeBtn.Text = "Mode: " .. tostring(entry.Mode or "Toggle")
    kpMobileBtn.Text = (quickBoundOptionKey == activePopupOptionKey) and "📱 Unpin Mobile Button" or "📱 Pin Mobile Quick Button"
end

local function openKeybindPopupFor(optionKey)
    activePopupOptionKey = optionKey
    waitingKeybindFor = nil
    refreshKeybindPopup()
    keybindPopup.Visible = true
end

kpClose.MouseButton1Click:Connect(function()
    waitingKeybindFor = nil
    keybindPopup.Visible = false
end)

kpKeyBtn.MouseButton1Click:Connect(function()
    if not activePopupOptionKey then return end
    waitingKeybindFor = activePopupOptionKey
    refreshKeybindPopup()
end)

kpModeBtn.MouseButton1Click:Connect(function()
    if not activePopupOptionKey then return end
    local entry = ensureBindEntry(activePopupOptionKey)
    local idx = table.find(bindModes, entry.Mode) or 1
    local nextMode = bindModes[(idx % #bindModes) + 1]
    entry.Mode = nextMode
    local reg = toggleRegistry[activePopupOptionKey]
    if nextMode == "Always" and reg then
        reg.SetState(true)
    end
    refreshMobileQuickButton()
    refreshKeybindPopup()
    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end
end)

kpMobileBtn.MouseButton1Click:Connect(function()
    if not activePopupOptionKey then return end
    if quickBoundOptionKey == activePopupOptionKey then
        quickBoundOptionKey = nil
    else
        quickBoundOptionKey = activePopupOptionKey
    end
    refreshMobileQuickButton()
    refreshKeybindPopup()
end)

kpClearBtn.MouseButton1Click:Connect(function()
    if not activePopupOptionKey then return end
    local entry = ensureBindEntry(activePopupOptionKey)
    entry.Key = "None"
    if quickBoundOptionKey == activePopupOptionKey then
        quickBoundOptionKey = nil
    end
    waitingKeybindFor = nil
    refreshMobileQuickButton()
    refreshKeybindPopup()
    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end
end)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if waitingKeybindFor then
        if input.UserInputType == Enum.UserInputType.Keyboard then
            local entry = ensureBindEntry(waitingKeybindFor)
            if input.KeyCode == Enum.KeyCode.Escape then
                entry.Key = "None"
            else
                entry.Key = input.KeyCode.Name
            end
            waitingKeybindFor = nil
            refreshKeybindPopup()
            if not isSelectedFromStarterPack and selectedConfigName ~= "" then
                saveConfig(selectedConfigName)
            end
        end
        return
    end

    if not gameProcessed and input.KeyCode == Enum.KeyCode.RightShift then
        mainFrame.Visible = not mainFrame.Visible
        return
    end

    if gameProcessed or input.UserInputType ~= Enum.UserInputType.Keyboard then
        return
    end

    for optionKey, entry in pairs(env.Config.Keybinds or {}) do
        if entry and entry.Key and entry.Key ~= "None" and input.KeyCode.Name == entry.Key then
            local reg = toggleRegistry[optionKey]
            if reg then
                local mode = entry.Mode or "Toggle"
                if mode == "Toggle" then
                    reg.SetState(not reg.GetState())
                    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
                        saveConfig(selectedConfigName)
                    end
                elseif mode == "Hold" then
                    reg.SetState(true)
                elseif mode == "Always" then
                    reg.SetState(true)
                end
                refreshMobileQuickButton()
            end
        end
    end
end)

UserInputService.InputEnded:Connect(function(input, gameProcessed)
    if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
    for optionKey, entry in pairs(env.Config.Keybinds or {}) do
        if entry and entry.Key and entry.Key ~= "None" and input.KeyCode.Name == entry.Key then
            local reg = toggleRegistry[optionKey]
            if reg and (entry.Mode or "Toggle") == "Hold" then
                reg.SetState(false)
                refreshMobileQuickButton()
            end
        end
    end
end)

runS.Heartbeat:Connect(function()
    for optionKey, entry in pairs(env.Config.Keybinds or {}) do
        if entry and (entry.Mode or "Toggle") == "Always" then
            local reg = toggleRegistry[optionKey]
            if reg and not reg.GetState() then
                reg.SetState(true)
                refreshMobileQuickButton()
            end
        end
    end
end)

local tabListContainer = Instance.new("ScrollingFrame")
tabListContainer.Size = UDim2.new(0, 126, 1, -48)
tabListContainer.Position = UDim2.new(0, 6, 0, 44)
tabListContainer.BackgroundColor3 = Color3.fromRGB(14, 14, 18)
tabListContainer.BorderSizePixel = 0
tabListContainer.CanvasSize = UDim2.new(0, 0, 0, 260)
tabListContainer.ScrollBarThickness = 3
tabListContainer.ZIndex = 101
tabListContainer.Parent = mainFrame

local tabListLayout = Instance.new("UIListLayout")
tabListLayout.SortOrder = Enum.SortOrder.LayoutOrder
tabListLayout.Padding = UDim.new(0, 4)
tabListLayout.Parent = tabListContainer

local contentContainer = Instance.new("Frame")
contentContainer.Size = UDim2.new(1, -142, 1, -48)
contentContainer.Position = UDim2.new(0, 136, 0, 44)
contentContainer.BackgroundColor3 = Color3.fromRGB(14, 14, 18)
contentContainer.BorderSizePixel = 0
contentContainer.ZIndex = 101
contentContainer.Parent = mainFrame

local tabsFolder = {}
local firstTab = true

local function addTab(name)
    local tabButton = Instance.new("TextButton")
    tabButton.Size = UDim2.new(1, -8, 0, 34)
    tabButton.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
    tabButton.TextColor3 = Color3.fromRGB(170, 170, 180)
    tabButton.Text = " " .. name
    tabButton.Font = Enum.Font.GothamMedium
    tabButton.TextSize = 13
    tabButton.TextXAlignment = Enum.TextXAlignment.Left
    tabButton.ZIndex = 102
    tabButton.Parent = tabListContainer

    local tCorner = Instance.new("UICorner")
    tCorner.CornerRadius = UDim.new(0, 6)
    tCorner.Parent = tabButton

    local tabContent = Instance.new("ScrollingFrame")
    tabContent.Size = UDim2.new(1, -10, 1, -10)
    tabContent.Position = UDim2.new(0, 5, 0, 5)
    tabContent.BackgroundTransparency = 1
    tabContent.CanvasSize = UDim2.new(0, 0, 0, 900)
    tabContent.ScrollBarThickness = 4
    tabContent.Visible = false
    tabContent.ZIndex = 102
    tabContent.Parent = contentContainer

    local cLayout = Instance.new("UIListLayout")
    cLayout.SortOrder = Enum.SortOrder.LayoutOrder
    cLayout.Padding = UDim.new(0, 8)
    cLayout.Parent = tabContent

    cLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        tabContent.CanvasSize = UDim2.new(0, 0, 0, cLayout.AbsoluteContentSize.Y + 24)
    end)

    if firstTab then
        tabContent.Visible = true
        tabButton.TextColor3 = Color3.fromRGB(0, 220, 255)
        tabButton.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
        firstTab = false
    end

    tabButton.MouseButton1Click:Connect(function()
        for _, t in pairs(tabsFolder) do
            t.content.Visible = false
            t.button.TextColor3 = Color3.fromRGB(170, 170, 180)
            t.button.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
        end
        tabContent.Visible = true
        tabButton.TextColor3 = Color3.fromRGB(0, 220, 255)
        tabButton.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
    end)

    table.insert(tabsFolder, {button = tabButton, content = tabContent})
    return tabContent
end

local function addToggle(tab, text, defaultConfig, callback, optionKey)
    local bindId = optionKey or text
    ensureBindEntry(bindId)

    local rowFrame = Instance.new("Frame")
    rowFrame.Size = UDim2.new(1, -8, 0, 38)
    rowFrame.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
    rowFrame.BorderSizePixel = 0
    rowFrame.Active = true
    rowFrame.ZIndex = 103
    rowFrame.Parent = tab

    local rCorner = Instance.new("UICorner")
    rCorner.CornerRadius = UDim.new(0, 6)
    rCorner.Parent = rowFrame

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -56, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.BackgroundTransparency = 1
    label.TextColor3 = Color3.fromRGB(220, 220, 230)
    label.Text = text
    label.Font = Enum.Font.GothamMedium
    label.TextSize = 12
    label.TextTruncate = Enum.TextTruncate.AtEnd
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.ZIndex = 104
    label.Parent = rowFrame

    local switchBtn = Instance.new("TextButton")
    switchBtn.Size = UDim2.new(0, 38, 0, 22)
    switchBtn.Position = UDim2.new(1, -44, 0.5, -11)
    switchBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
    switchBtn.Text = ""
    switchBtn.AutoButtonColor = false
    switchBtn.ZIndex = 105
    switchBtn.Parent = rowFrame

    local sCorner = Instance.new("UICorner")
    sCorner.CornerRadius = UDim.new(1, 0)
    sCorner.Parent = switchBtn

    local circle = Instance.new("Frame")
    circle.Size = UDim2.new(0, 16, 0, 16)
    circle.Position = UDim2.new(0, 3, 0.5, -8)
    circle.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
    circle.ZIndex = 106
    circle.Parent = switchBtn

    local cCorner = Instance.new("UICorner")
    cCorner.CornerRadius = UDim.new(1, 0)
    cCorner.Parent = circle

    local enabled = defaultConfig and true or false

    local function updateVisual(state)
        if state then
            circle.Position = UDim2.new(1, -19, 0.5, -8)
            circle.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
            switchBtn.BackgroundColor3 = Color3.fromRGB(0, 220, 255)
        else
            circle.Position = UDim2.new(0, 3, 0.5, -8)
            circle.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
            switchBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
        end
    end

    local function setStateInternal(state)
        enabled = state and true or false
        updateVisual(enabled)
        callback(enabled)
        if quickBoundOptionKey == bindId then
            refreshMobileQuickButton()
        end
    end

    updateVisual(enabled)

    local function toggleAction()
        local entry = ensureBindEntry(bindId)
        if entry.Mode == "Always" then
            setStateInternal(true)
        else
            setStateInternal(not enabled)
        end
        if not isSelectedFromStarterPack and selectedConfigName ~= "" then
            saveConfig(selectedConfigName)
        end
    end

    switchBtn.MouseButton1Click:Connect(toggleAction)

    local function openBindMenu(input)
        if input.UserInputType == Enum.UserInputType.MouseButton2 then
            openKeybindPopupFor(bindId)
        end
    end

    rowFrame.InputBegan:Connect(openBindMenu)
    label.InputBegan:Connect(openBindMenu)
    switchBtn.InputBegan:Connect(openBindMenu)

    local api = {
        Label = text,
        SetState = setStateInternal,
        GetState = function() return enabled end,
    }
    toggleRegistry[bindId] = api
    return api
end

local function addButton(tab, text, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -8, 0, 36)
    btn.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
    btn.TextColor3 = Color3.fromRGB(0, 220, 255)
    btn.Text = text
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 13
    btn.AutoButtonColor = false
    btn.ZIndex = 103
    btn.Parent = tab

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 6)
    corner.Parent = btn

    btn.MouseButton1Click:Connect(callback)
    return btn
end

-- ==================== TWORZENIE ZAKŁADEK ====================
local tabLegit = addTab("🎯 Legitbot")
local tabRage = addTab("🔥 Rage")
local tabPlayer = addTab("👤 Player")
local tabVisuals = addTab("👑 Visuals")
local tabHud = addTab("🖥️ Hud")
local tabSettings = addTab("⚙️ Settings")

local rageSettingsFrame = Instance.new("Frame")
rageSettingsFrame.Size = UDim2.new(1, -8, 0, 102)
rageSettingsFrame.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
rageSettingsFrame.BorderSizePixel = 0
rageSettingsFrame.Visible = env.Config.RagebotEnabled
rageSettingsFrame.ZIndex = 103
rageSettingsFrame.Parent = tabRage

local rsCorner = Instance.new("UICorner")
rsCorner.CornerRadius = UDim.new(0, 6)
rsCorner.Parent = rageSettingsFrame

local rageLabel = Instance.new("TextLabel")
rageLabel.Size = UDim2.new(1, -12, 0, 20)
rageLabel.Position = UDim2.new(0, 6, 0, 2)
rageLabel.BackgroundTransparency = 1
rageLabel.Text = "--- Rage Settings (Range: INF) ---"
rageLabel.TextColor3 = Color3.fromRGB(0, 220, 255)
rageLabel.Font = Enum.Font.GothamBold
rageLabel.TextSize = 12
rageLabel.ZIndex = 104
rageLabel.Parent = rageSettingsFrame

local slotsList = {"Primary", "Secondary", "Melee"}
local currentSlotIndex = table.find(slotsList, env.Config.WeaponSlot) or 1

local weaponBtn = Instance.new("TextButton")
weaponBtn.Size = UDim2.new(1, -16, 0, 30)
weaponBtn.Position = UDim2.new(0, 8, 0, 24)
weaponBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
weaponBtn.TextColor3 = Color3.fromRGB(0, 220, 255)
weaponBtn.Text = "Weapon: " .. env.Config.WeaponSlot
weaponBtn.Font = Enum.Font.GothamBold
weaponBtn.TextSize = 12
weaponBtn.AutoButtonColor = false
weaponBtn.ZIndex = 104
weaponBtn.Parent = rageSettingsFrame

local wBtnCorner = Instance.new("UICorner")
wBtnCorner.CornerRadius = UDim.new(0, 6)
wBtnCorner.Parent = weaponBtn

weaponBtn.MouseButton1Click:Connect(function()
    currentSlotIndex = currentSlotIndex % #slotsList + 1
    local newSlot = slotsList[currentSlotIndex]
    env.Config.WeaponSlot = newSlot
    weaponBtn.Text = "Weapon: " .. newSlot
    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end
end)

local rageTimeLabel = Instance.new("TextLabel")
rageTimeLabel.Size = UDim2.new(0.65, -8, 0, 28)
rageTimeLabel.Position = UDim2.new(0, 8, 0, 62)
rageTimeLabel.BackgroundTransparency = 1
rageTimeLabel.Text = "Time Ragebot (0.1 - 5): " .. tostring(env.Config.RagebotAttackTime)
rageTimeLabel.TextColor3 = Color3.fromRGB(220, 220, 230)
rageTimeLabel.Font = Enum.Font.GothamMedium
rageTimeLabel.TextSize = 12
rageTimeLabel.TextXAlignment = Enum.TextXAlignment.Left
rageTimeLabel.ZIndex = 104
rageTimeLabel.Parent = rageSettingsFrame

local rageTimeBox = Instance.new("TextBox")
rageTimeBox.Size = UDim2.new(0.32, -8, 0, 28)
rageTimeBox.Position = UDim2.new(0.67, 0, 0, 62)
rageTimeBox.BackgroundColor3 = Color3.fromRGB(32, 32, 42)
rageTimeBox.TextColor3 = Color3.fromRGB(0, 220, 255)
rageTimeBox.Text = tostring(env.Config.RagebotAttackTime)
rageTimeBox.Font = Enum.Font.GothamBold
rageTimeBox.TextSize = 12
rageTimeBox.ClearTextOnFocus = false
rageTimeBox.ZIndex = 104
rageTimeBox.Parent = rageSettingsFrame

local rtCorner = Instance.new("UICorner")
rtCorner.CornerRadius = UDim.new(0, 5)
rtCorner.Parent = rageTimeBox

local function setRagebotAttackTime(val)
    local num = tonumber(val)
    if not num then
        rageTimeBox.Text = tostring(env.Config.RagebotAttackTime)
        return
    end
    num = math.clamp(num, 0.1, 5)
    num = math.floor(num * 100 + 0.5) / 100
    env.Config.RagebotAttackTime = num
    rageTimeBox.Text = tostring(num)
    rageTimeLabel.Text = "Time Ragebot (0.1 - 5): " .. tostring(num)
    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end
end

rageTimeBox.FocusLost:Connect(function()
    setRagebotAttackTime(rageTimeBox.Text)
end)

local voidspamSettingsFrame = Instance.new("Frame")
voidspamSettingsFrame.Size = UDim2.new(1, -8, 0, 66)
voidspamSettingsFrame.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
voidspamSettingsFrame.BorderSizePixel = 0
voidspamSettingsFrame.Visible = env.Config.RagebotEnabled and env.Config.VoidspamEnabled
voidspamSettingsFrame.ZIndex = 103
voidspamSettingsFrame.Parent = tabRage

local vsCorner = Instance.new("UICorner")
vsCorner.CornerRadius = UDim.new(0, 6)
vsCorner.Parent = voidspamSettingsFrame

local vsTitle = Instance.new("TextLabel")
vsTitle.Size = UDim2.new(1, -16, 0, 20)
vsTitle.Position = UDim2.new(0, 8, 0, 4)
vsTitle.BackgroundTransparency = 1
vsTitle.Text = "--- Voidspam Settings (-10T / +100B) ---"
vsTitle.TextColor3 = Color3.fromRGB(0, 220, 255)
vsTitle.Font = Enum.Font.GothamBold
vsTitle.TextSize = 11
vsTitle.TextXAlignment = Enum.TextXAlignment.Left
vsTitle.ZIndex = 104
vsTitle.Parent = voidspamSettingsFrame

local timeVoidLabel = Instance.new("TextLabel")
timeVoidLabel.Size = UDim2.new(0.65, -8, 0, 28)
timeVoidLabel.Position = UDim2.new(0, 8, 0, 28)
timeVoidLabel.BackgroundTransparency = 1
timeVoidLabel.Text = "Time in Void (0.1 - 5): " .. tostring(env.Config.TimeInVoid)
timeVoidLabel.TextColor3 = Color3.fromRGB(220, 220, 230)
timeVoidLabel.Font = Enum.Font.GothamMedium
timeVoidLabel.TextSize = 12
timeVoidLabel.TextXAlignment = Enum.TextXAlignment.Left
timeVoidLabel.ZIndex = 104
timeVoidLabel.Parent = voidspamSettingsFrame

local timeVoidBox = Instance.new("TextBox")
timeVoidBox.Size = UDim2.new(0.32, -8, 0, 28)
timeVoidBox.Position = UDim2.new(0.67, 0, 0, 28)
timeVoidBox.BackgroundColor3 = Color3.fromRGB(32, 32, 42)
timeVoidBox.TextColor3 = Color3.fromRGB(0, 220, 255)
timeVoidBox.Text = tostring(env.Config.TimeInVoid)
timeVoidBox.Font = Enum.Font.GothamBold
timeVoidBox.TextSize = 12
timeVoidBox.ClearTextOnFocus = false
timeVoidBox.ZIndex = 104
timeVoidBox.Parent = voidspamSettingsFrame

local tvCorner = Instance.new("UICorner")
tvCorner.CornerRadius = UDim.new(0, 5)
tvCorner.Parent = timeVoidBox

local function updateVoidspamVisibility()
    voidspamSettingsFrame.Visible = (env.Config.RagebotEnabled and env.Config.VoidspamEnabled)
end

local function setTimeInVoid(val)
    local num = tonumber(val)
    if not num then
        timeVoidBox.Text = tostring(env.Config.TimeInVoid)
        return
    end
    num = math.clamp(num, 0.1, 5)
    num = math.floor(num * 100 + 0.5) / 100
    env.Config.TimeInVoid = num
    timeVoidBox.Text = tostring(num)
    timeVoidLabel.Text = "Time in Void (0.1 - 5): " .. tostring(num)
    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end
end

timeVoidBox.FocusLost:Connect(function()
    setTimeInVoid(timeVoidBox.Text)
end)

rageRef = addToggle(tabRage, "Ragebot & Fake Position", env.Config.RagebotEnabled, function(val)
    env.Config.RagebotEnabled = val
    env.Config.Enabled = val
    rageSettingsFrame.Visible = val
    updateVoidspamVisibility()
    setCharacterInvisible(val)
    if not val then currentPhaseText = "IDLE" end
    updateRagebotStatusHUD()
end, "RagebotEnabled")

voidspamRef = addToggle(tabRage, "Voidspam", env.Config.VoidspamEnabled, function(val)
    env.Config.VoidspamEnabled = val
    updateVoidspamVisibility()
end, "VoidspamEnabled")

aaRef = addToggle(tabRage, "Anti-Aim (Body 90°)", env.Config.AntiAimEnabled, function(val)
    env.Config.AntiAimEnabled = val
end, "AntiAimEnabled")

local aaModes = {"Right 90°", "Left 90°", "Jitter 90°"}
local currentAaIndex = table.find(aaModes, env.Config.AntiAimMode) or 1
local aaModeBtn = addButton(tabRage, "Anti-Aim Mode: " .. env.Config.AntiAimMode, function() end)
aaModeBtn.MouseButton1Click:Connect(function()
    currentAaIndex = currentAaIndex % #aaModes + 1
    local chosenMode = aaModes[currentAaIndex]
    env.Config.AntiAimMode = chosenMode
    aaModeBtn.Text = "Anti-Aim Mode: " .. chosenMode
    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end
end)

underRef = addToggle(tabRage, "Underground", env.Config.UndergroundEnabled, function(val)
    env.Config.UndergroundEnabled = val
    if not val then
        pcall(function()
            local char = lplr.Character
            if char and char:FindFirstChild("HumanoidRootPart") then
                char.HumanoidRootPart.AssemblyLinearVelocity = Vector3.zero
            end
        end)
    end
end, "UndergroundEnabled")

triggersRef = addToggle(tabLegit, "Triggerbot", env.Config.TriggerbotEnabled, function(val)
    env.Config.TriggerbotEnabled = val
end, "TriggerbotEnabled")

-- ==================== SEKCJA PLAYER & ZAPISYWANE ANIMACJE W CFG ====================
local playerSectionLabel = Instance.new("TextLabel")
playerSectionLabel.Size = UDim2.new(1, 0, 0, 20)
playerSectionLabel.BackgroundTransparency = 1
playerSectionLabel.Text = "--- Camera & Movement ---"
playerSectionLabel.TextColor3 = Color3.fromRGB(0, 220, 255)
playerSectionLabel.Font = Enum.Font.GothamBold
playerSectionLabel.TextSize = 12
playerSectionLabel.Parent = tabPlayer

thirdPersonRef = addToggle(tabPlayer, "Third Person", env.Config.ThirdPersonEnabled, function(val)
    env.Config.ThirdPersonEnabled = val
    applyThirdPerson(val)
    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end
end, "ThirdPersonEnabled")

local emoteSectionLabel = Instance.new("TextLabel")
emoteSectionLabel.Size = UDim2.new(1, 0, 0, 20)
emoteSectionLabel.BackgroundTransparency = 1
emoteSectionLabel.Text = "--- Custom Animation IDs (CFG) ---"
emoteSectionLabel.TextColor3 = Color3.fromRGB(0, 220, 255)
emoteSectionLabel.Font = Enum.Font.GothamBold
emoteSectionLabel.TextSize = 12
emoteSectionLabel.Parent = tabPlayer

animStatusLabel = Instance.new("TextLabel")
animStatusLabel.Size = UDim2.new(1, -8, 0, 18)
animStatusLabel.BackgroundTransparency = 1
animStatusLabel.Text = "Wpisz ID i kliknij Odtwórz (zapisuje w CFG)"
animStatusLabel.TextColor3 = Color3.fromRGB(160, 160, 175)
animStatusLabel.Font = Enum.Font.GothamMedium
animStatusLabel.TextSize = 11
animStatusLabel.TextXAlignment = Enum.TextXAlignment.Left
animStatusLabel.ZIndex = 103
animStatusLabel.Parent = tabPlayer

local animTextBox = Instance.new("TextBox")
animTextBox.Size = UDim2.new(1, -8, 0, 36)
animTextBox.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
animTextBox.TextColor3 = Color3.fromRGB(255, 255, 255)
animTextBox.PlaceholderText = "Wpisz ID animacji..."
animTextBox.PlaceholderColor3 = Color3.fromRGB(120, 120, 130)
animTextBox.Text = ""
animTextBox.Font = Enum.Font.GothamMedium
animTextBox.TextSize = 13
animTextBox.ClearTextOnFocus = false
animTextBox.ZIndex = 103
animTextBox.Parent = tabPlayer

local boxCorner = Instance.new("UICorner")
boxCorner.CornerRadius = UDim.new(0, 6)
boxCorner.Parent = animTextBox

addButton(tabPlayer, "▶️ Odtwórz i zapisz ID w CFG", function()
    playCustomEmote(animTextBox.Text)
end)

animTextBox.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        playCustomEmote(animTextBox.Text)
    end
end)

addButton(tabPlayer, "⏹️ Zatrzymaj animację", function()
    stopCustomEmote()
end)

local animListFrame = Instance.new("ScrollingFrame")
animListFrame.Size = UDim2.new(1, -8, 0, 104)
animListFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
animListFrame.BorderSizePixel = 0
animListFrame.ScrollBarThickness = 3
animListFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
animListFrame.ZIndex = 103
animListFrame.Parent = tabPlayer

local animListCorner = Instance.new("UICorner")
animListCorner.CornerRadius = UDim.new(0, 6)
animListCorner.Parent = animListFrame

local animListStroke = Instance.new("UIStroke")
animListStroke.Color = Color3.fromRGB(45, 45, 55)
animListStroke.Thickness = 1
animListStroke.Parent = animListFrame

local animListLayout = Instance.new("UIListLayout")
animListLayout.SortOrder = Enum.SortOrder.LayoutOrder
animListLayout.Padding = UDim.new(0, 4)
animListLayout.Parent = animListFrame

local animListPadding = Instance.new("UIPadding")
animListPadding.PaddingTop = UDim.new(0, 5)
animListPadding.PaddingBottom = UDim.new(0, 5)
animListPadding.PaddingLeft = UDim.new(0, 5)
animListPadding.PaddingRight = UDim.new(0, 5)
animListPadding.Parent = animListFrame

animListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    animListFrame.CanvasSize = UDim2.new(0, 0, 0, animListLayout.AbsoluteContentSize.Y + 12)
end)

refreshAnimationListUI = function()
    for _, child in ipairs(animListFrame:GetChildren()) do
        if child:IsA("TextButton") or child:IsA("TextLabel") then
            child:Destroy()
        end
    end

    local list = normalizeAnimList(env.Config.SavedAnimations)
    env.Config.SavedAnimations = list

    if #list == 0 then
        local emptyAnimLabel = Instance.new("TextLabel")
        emptyAnimLabel.Size = UDim2.new(1, -6, 0, 28)
        emptyAnimLabel.BackgroundTransparency = 1
        emptyAnimLabel.TextColor3 = Color3.fromRGB(130, 130, 145)
        emptyAnimLabel.Text = "Brak zapisanych ID w CFG"
        emptyAnimLabel.Font = Enum.Font.GothamMedium
        emptyAnimLabel.TextSize = 11
        emptyAnimLabel.ZIndex = 104
        emptyAnimLabel.Parent = animListFrame
        return
    end

    for _, numId in ipairs(list) do
        local isSelected = (selectedAnimId == numId)
        local itemBtn = Instance.new("TextButton")
        itemBtn.Size = UDim2.new(1, -6, 0, 28)
        itemBtn.BackgroundColor3 = isSelected and Color3.fromRGB(0, 140, 175) or Color3.fromRGB(28, 28, 36)
        itemBtn.TextColor3 = isSelected and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(210, 210, 220)
        itemBtn.Text = (isSelected and "  ▶ ID: " or "  • ID: ") .. tostring(numId)
        itemBtn.Font = isSelected and Enum.Font.GothamBold or Enum.Font.GothamMedium
        itemBtn.TextSize = 12
        itemBtn.TextXAlignment = Enum.TextXAlignment.Left
        itemBtn.AutoButtonColor = false
        itemBtn.ZIndex = 104
        itemBtn.Parent = animListFrame

        local itemCorner = Instance.new("UICorner")
        itemCorner.CornerRadius = UDim.new(0, 5)
        itemCorner.Parent = itemBtn

        itemBtn.MouseButton1Click:Connect(function()
            selectedAnimId = numId
            animTextBox.Text = tostring(numId)
            playCustomEmote(numId)
        end)
    end
end

addButton(tabPlayer, "🗑️ Usuń wybrane ID z CFG", function()
    local targetId = tonumber(tostring(animTextBox.Text or ""):match("%d+")) or selectedAnimId
    if targetId then
        removeAnimationIdFromCfg(targetId)
    end
end)

refreshAnimationListUI()

-- ==================== SEKCJA HUD ====================
local hudSectionLabel = Instance.new("TextLabel")
hudSectionLabel.Size = UDim2.new(1, 0, 0, 20)
hudSectionLabel.BackgroundTransparency = 1
hudSectionLabel.Text = "--- HUD Elements ---"
hudSectionLabel.TextColor3 = Color3.fromRGB(0, 220, 255)
hudSectionLabel.Font = Enum.Font.GothamBold
hudSectionLabel.TextSize = 12
hudSectionLabel.Parent = tabHud

statusRef = addToggle(tabHud, "Ragebot Status", env.Config.RagebotStatusEnabled, function(val)
    env.Config.RagebotStatusEnabled = val
    updateRagebotStatusHUD()
end, "RagebotStatusEnabled")

local fontBtn = addButton(tabHud, "Status Font: " .. env.Config.StatusFont, function() end)
fontBtn.MouseButton1Click:Connect(function()
    currentFontIndex = currentFontIndex % #fontList + 1
    local chosenFont = fontList[currentFontIndex]
    applyStatusFont(chosenFont)
    fontBtn.Text = "Status Font: " .. chosenFont
    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end
end)

chinaRef = addToggle(tabVisuals, "China Hat", env.ChinaHatSettings.enabled, function(val)
    applyChinaHat(val)
    if not isSelectedFromStarterPack and selectedConfigName ~= "" then
        saveConfig(selectedConfigName)
    end
end, "ChinaHatEnabled")

-- ==================== SEKCJA SETTINGS (CONFIG LIST + STARTER PACK CFG) ====================
local cfgTitleLabel = Instance.new("TextLabel")
cfgTitleLabel.Size = UDim2.new(1, -8, 0, 20)
cfgTitleLabel.BackgroundTransparency = 1
cfgTitleLabel.Text = "--- Config List Manager ---"
cfgTitleLabel.TextColor3 = Color3.fromRGB(0, 220, 255)
cfgTitleLabel.Font = Enum.Font.GothamBold
cfgTitleLabel.TextSize = 12
cfgTitleLabel.ZIndex = 103
cfgTitleLabel.Parent = tabSettings

selectedCfgStatus = Instance.new("TextLabel")
selectedCfgStatus.Size = UDim2.new(1, -8, 0, 20)
selectedCfgStatus.BackgroundTransparency = 1
selectedCfgStatus.Text = "Wybrany CFG: brak"
selectedCfgStatus.TextColor3 = Color3.fromRGB(220, 220, 230)
selectedCfgStatus.Font = Enum.Font.GothamMedium
selectedCfgStatus.TextSize = 12
selectedCfgStatus.TextXAlignment = Enum.TextXAlignment.Left
selectedCfgStatus.ZIndex = 103
selectedCfgStatus.Parent = tabSettings

local cfgNameBox = Instance.new("TextBox")
cfgNameBox.Size = UDim2.new(1, -8, 0, 34)
cfgNameBox.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
cfgNameBox.TextColor3 = Color3.fromRGB(255, 255, 255)
cfgNameBox.PlaceholderText = "Wpisz nazwę nowego CFG..."
cfgNameBox.PlaceholderColor3 = Color3.fromRGB(120, 120, 130)
cfgNameBox.Text = ""
cfgNameBox.Font = Enum.Font.GothamMedium
cfgNameBox.TextSize = 12
cfgNameBox.ClearTextOnFocus = false
cfgNameBox.ZIndex = 103
cfgNameBox.Parent = tabSettings

local cfgBoxCorner = Instance.new("UICorner")
cfgBoxCorner.CornerRadius = UDim.new(0, 6)
cfgBoxCorner.Parent = cfgNameBox

local cfgListFrame = Instance.new("ScrollingFrame")
cfgListFrame.Size = UDim2.new(1, -8, 0, 105)
cfgListFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
cfgListFrame.BorderSizePixel = 0
cfgListFrame.ScrollBarThickness = 3
cfgListFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
cfgListFrame.ZIndex = 103
cfgListFrame.Parent = tabSettings

local cfgListCorner = Instance.new("UICorner")
cfgListCorner.CornerRadius = UDim.new(0, 6)
cfgListCorner.Parent = cfgListFrame

local cfgListStroke = Instance.new("UIStroke")
cfgListStroke.Color = Color3.fromRGB(45, 45, 55)
cfgListStroke.Thickness = 1
cfgListStroke.Parent = cfgListFrame

local cfgListLayout = Instance.new("UIListLayout")
cfgListLayout.SortOrder = Enum.SortOrder.LayoutOrder
cfgListLayout.Padding = UDim.new(0, 4)
cfgListLayout.Parent = cfgListFrame

local cfgListPadding = Instance.new("UIPadding")
cfgListPadding.PaddingTop = UDim.new(0, 5)
cfgListPadding.PaddingBottom = UDim.new(0, 5)
cfgListPadding.PaddingLeft = UDim.new(0, 5)
cfgListPadding.PaddingRight = UDim.new(0, 5)
cfgListPadding.Parent = cfgListFrame

cfgListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    cfgListFrame.CanvasSize = UDim2.new(0, 0, 0, cfgListLayout.AbsoluteContentSize.Y + 12)
end)

local refreshStarterPackListUI = nil

local function refreshConfigListUI()
    for _, child in ipairs(cfgListFrame:GetChildren()) do
        if child:IsA("TextButton") or child:IsA("TextLabel") then
            child:Destroy()
        end
    end

    local configs = listAllConfigs()
    if #configs == 0 then
        local emptyLabel = Instance.new("TextLabel")
        emptyLabel.Size = UDim2.new(1, -6, 0, 28)
        emptyLabel.BackgroundTransparency = 1
        emptyLabel.TextColor3 = Color3.fromRGB(130, 130, 145)
        emptyLabel.Text = "Brak zapisanych CFG"
        emptyLabel.Font = Enum.Font.GothamMedium
        emptyLabel.TextSize = 11
        emptyLabel.ZIndex = 104
        emptyLabel.Parent = cfgListFrame
        return
    end

    for _, cfgName in ipairs(configs) do
        local isSelected = (not isSelectedFromStarterPack) and (cfgName == selectedConfigName)
        local itemBtn = Instance.new("TextButton")
        itemBtn.Size = UDim2.new(1, -6, 0, 28)
        itemBtn.BackgroundColor3 = isSelected and Color3.fromRGB(0, 140, 175) or Color3.fromRGB(28, 28, 36)
        itemBtn.TextColor3 = isSelected and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(210, 210, 220)
        itemBtn.Text = (isSelected and "  ▶ " or "  • ") .. cfgName
        itemBtn.Font = isSelected and Enum.Font.GothamBold or Enum.Font.GothamMedium
        itemBtn.TextSize = 12
        itemBtn.TextXAlignment = Enum.TextXAlignment.Left
        itemBtn.AutoButtonColor = false
        itemBtn.ZIndex = 104
        itemBtn.Parent = cfgListFrame

        local itemCorner = Instance.new("UICorner")
        itemCorner.CornerRadius = UDim.new(0, 5)
        itemCorner.Parent = itemBtn

        itemBtn.MouseButton1Click:Connect(function()
            isSelectedFromStarterPack = false
            selectedConfigName = cfgName
            cfgNameBox.Text = cfgName
            selectedCfgStatus.Text = "Wybrany CFG: " .. selectedConfigName
            refreshConfigListUI()
            if refreshStarterPackListUI then refreshStarterPackListUI() end
        end)
    end
end

local function applyConfigTableToState(data, labelText)
    if type(data) ~= "table" then return end

    for k, v in pairs(data) do
        if k == "MaxDistanceFromTarget" or v == "INF" then
            env.Config.MaxDistanceFromTarget = math.huge
        elseif k == "SavedAnimations" then
            env.Config.SavedAnimations = normalizeAnimList(v)
        elseif k == "Keybinds" and type(v) == "table" then
            env.Config.Keybinds = deepCopyTable(v)
        else
            env.Config[k] = v
        end
    end

    env.Config.MaxDistanceFromTarget = math.huge
    env.Config.Keybinds = env.Config.Keybinds or {}
    env.Config.SavedAnimations = normalizeAnimList(env.Config.SavedAnimations)

    local rageState = (env.Config.RagebotEnabled == true) or (data.RagebotEnabled == true)
    local voidspamState = (env.Config.VoidspamEnabled == true)
    local aaState = (env.Config.AntiAimEnabled == true)
    local underState = (env.Config.UndergroundEnabled == true)
    local triggerState = (env.Config.TriggerbotEnabled == true)
    local tpState = (env.Config.ThirdPersonEnabled == true)
    local statusState = (env.Config.RagebotStatusEnabled == true)
    local chinaState = (env.Config.ChinaHatEnabled == true)

    env.Config.RagebotEnabled = rageState
    env.Config.Enabled = rageState or (env.Config.Enabled == true)

    if triggersRef then triggersRef.SetState(triggerState) end
    if rageRef then rageRef.SetState(rageState) end
    if voidspamRef then voidspamRef.SetState(voidspamState) end
    if aaRef then aaRef.SetState(aaState) end
    if underRef then underRef.SetState(underState) end
    if thirdPersonRef then thirdPersonRef.SetState(tpState) end
    if statusRef then statusRef.SetState(statusState) end
    if chinaRef then chinaRef.SetState(chinaState) end

    rageSettingsFrame.Visible = rageState

    currentAaIndex = table.find(aaModes, env.Config.AntiAimMode) or 1
    aaModeBtn.Text = "Anti-Aim Mode: " .. aaModes[currentAaIndex]

    currentFontIndex = table.find(fontList, env.Config.StatusFont) or 1
    applyStatusFont(fontList[currentFontIndex])
    fontBtn.Text = "Status Font: " .. fontList[currentFontIndex]

    setTimeInVoid(env.Config.TimeInVoid)
    setRagebotAttackTime(env.Config.RagebotAttackTime)

    currentSlotIndex = table.find(slotsList, env.Config.WeaponSlot) or 1
    weaponBtn.Text = "Weapon: " .. env.Config.WeaponSlot

    selectedAnimId = env.Config.SavedAnimations[1]
    if refreshAnimationListUI then
        refreshAnimationListUI()
    end

    updateVoidspamVisibility()
    updateRagebotStatusHUD()
    refreshMobileQuickButton()
    refreshConfigListUI()
    if refreshStarterPackListUI then refreshStarterPackListUI() end
    if labelText and selectedCfgStatus then
        selectedCfgStatus.Text = labelText
    end
end

local function loadConfigByName(cfgName)
    local name = sanitizeCfgName(cfgName or selectedConfigName)
    if name == "" then
        selectedCfgStatus.Text = "Wybierz lub wpisz nazwę CFG"
        return
    end
    isSelectedFromStarterPack = false
    selectedConfigName = name
    cfgNameBox.Text = name

    local rawContent = nil
    pcall(function()
        if typeof(isfile) == "function" and typeof(readfile) == "function" then
            local path = getCfgFilePath(name)
            if isfile(path) then
                rawContent = readfile(path)
            end
        end
    end)

    if not rawContent and env.MemoryConfigs[name] then
        rawContent = env.MemoryConfigs[name]
    end

    if not rawContent then
        selectedCfgStatus.Text = "Brak pliku dla: " .. name
        return
    end

    local okDecode, data = pcall(function()
        return HttpService:JSONDecode(rawContent)
    end)
    if not okDecode or type(data) ~= "table" then
        selectedCfgStatus.Text = "Błąd odczytu: " .. name
        return
    end

    applyConfigTableToState(data, "Załadowano CFG: " .. name .. " (" .. tostring(#env.Config.SavedAnimations) .. " ID)")
end

local function loadStarterPackConfig(packName)
    local chosen = StarterPackConfigs[packName] and packName or "Rage StarterPack"
    local preset = StarterPackConfigs[chosen]
    if not preset then return end

    selectedStarterPackName = chosen
    isSelectedFromStarterPack = true

    local merged = deepCopyTable(env.Config)
    for k, v in pairs(preset) do
        merged[k] = v
    end
    merged.Enabled = true
    merged.RagebotEnabled = true

    applyConfigTableToState(merged, "Starter Pack: " .. chosen .. " (Ragebot ON)")
end

addButton(tabSettings, "📂 Załaduj wybrany CFG", function()
    local targetName = sanitizeCfgName(cfgNameBox.Text ~= "" and cfgNameBox.Text or selectedConfigName)
    loadConfigByName(targetName)
end)

addButton(tabSettings, "💾 Zapisz / Utwórz CFG", function()
    local targetName = sanitizeCfgName(cfgNameBox.Text ~= "" and cfgNameBox.Text or selectedConfigName)
    if targetName == "" then
        selectedCfgStatus.Text = "Wpisz najpierw nazwę CFG!"
        return
    end
    saveConfig(targetName)
    cfgNameBox.Text = targetName
    selectedCfgStatus.Text = "Zapisano CFG: " .. targetName .. " (" .. tostring(#env.Config.SavedAnimations) .. " ID)"
    refreshConfigListUI()
    if refreshStarterPackListUI then refreshStarterPackListUI() end
end)

addButton(tabSettings, "🔄 Odśwież listę CFG", function()
    refreshConfigListUI()
    if refreshStarterPackListUI then refreshStarterPackListUI() end
    selectedCfgStatus.Text = isSelectedFromStarterPack
        and ("Starter Pack: " .. selectedStarterPackName)
        or (selectedConfigName ~= "" and ("Wybrany CFG: " .. selectedConfigName) or "Wybrany CFG: brak")
end)

addButton(tabSettings, "🗑️ Usuń wybrany CFG", function()
    if isSelectedFromStarterPack then
        selectedCfgStatus.Text = "Starter Pack Cfg nie można usuwać!"
        return
    end
    local targetName = sanitizeCfgName(cfgNameBox.Text ~= "" and cfgNameBox.Text or selectedConfigName)
    if targetName == "" then return end
    deleteConfig(targetName)
    local remaining = listAllConfigs()
    selectedConfigName = remaining[1] or ""
    cfgNameBox.Text = selectedConfigName
    selectedCfgStatus.Text = selectedConfigName ~= "" and ("Wybrany CFG: " .. selectedConfigName) or "Wybrany CFG: brak"
    refreshConfigListUI()
end)

-- ==================== SEKCJA STARTER PACK CFG (READ-ONLY) ====================
local starterTitleLabel = Instance.new("TextLabel")
starterTitleLabel.Size = UDim2.new(1, -8, 0, 20)
starterTitleLabel.BackgroundTransparency = 1
starterTitleLabel.Text = "--- Starter Pack Cfg (Read-Only) ---"
starterTitleLabel.TextColor3 = Color3.fromRGB(255, 165, 50)
starterTitleLabel.Font = Enum.Font.GothamBold
starterTitleLabel.TextSize = 12
starterTitleLabel.ZIndex = 103
starterTitleLabel.Parent = tabSettings

local starterInfoLabel = Instance.new("TextLabel")
starterInfoLabel.Size = UDim2.new(1, -8, 0, 18)
starterInfoLabel.BackgroundTransparency = 1
starterInfoLabel.Text = "Gotowe presety (brak zapisu i dodawania nowych)"
starterInfoLabel.TextColor3 = Color3.fromRGB(150, 150, 165)
starterInfoLabel.Font = Enum.Font.GothamMedium
starterInfoLabel.TextSize = 11
starterInfoLabel.TextXAlignment = Enum.TextXAlignment.Left
starterInfoLabel.ZIndex = 103
starterInfoLabel.Parent = tabSettings

local starterListFrame = Instance.new("ScrollingFrame")
starterListFrame.Size = UDim2.new(1, -8, 0, 68)
starterListFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
starterListFrame.BorderSizePixel = 0
starterListFrame.ScrollBarThickness = 3
starterListFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
starterListFrame.ZIndex = 103
starterListFrame.Parent = tabSettings

local starterCorner = Instance.new("UICorner")
starterCorner.CornerRadius = UDim.new(0, 6)
starterCorner.Parent = starterListFrame

local starterStroke = Instance.new("UIStroke")
starterStroke.Color = Color3.fromRGB(55, 48, 38)
starterStroke.Thickness = 1
starterStroke.Parent = starterListFrame

local starterLayout = Instance.new("UIListLayout")
starterLayout.SortOrder = Enum.SortOrder.LayoutOrder
starterLayout.Padding = UDim.new(0, 4)
starterLayout.Parent = starterListFrame

local starterPadding = Instance.new("UIPadding")
starterPadding.PaddingTop = UDim.new(0, 5)
starterPadding.PaddingBottom = UDim.new(0, 5)
starterPadding.PaddingLeft = UDim.new(0, 5)
starterPadding.PaddingRight = UDim.new(0, 5)
starterPadding.Parent = starterListFrame

starterLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    starterListFrame.CanvasSize = UDim2.new(0, 0, 0, starterLayout.AbsoluteContentSize.Y + 12)
end)

refreshStarterPackListUI = function()
    for _, child in ipairs(starterListFrame:GetChildren()) do
        if child:IsA("TextButton") then
            child:Destroy()
        end
    end

    for _, packName in ipairs(starterPackOrder) do
        local isSelected = isSelectedFromStarterPack and (selectedStarterPackName == packName)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, -6, 0, 28)
        btn.BackgroundColor3 = isSelected and Color3.fromRGB(185, 110, 25) or Color3.fromRGB(30, 28, 24)
        btn.TextColor3 = isSelected and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(240, 200, 140)
        btn.Text = (isSelected and "  ▶ " or "  ⚡ ") .. packName .. " [Ragebot]"
        btn.Font = isSelected and Enum.Font.GothamBold or Enum.Font.GothamMedium
        btn.TextSize = 12
        btn.TextXAlignment = Enum.TextXAlignment.Left
        btn.AutoButtonColor = false
        btn.ZIndex = 104
        btn.Parent = starterListFrame

        local itemCorner = Instance.new("UICorner")
        itemCorner.CornerRadius = UDim.new(0, 5)
        itemCorner.Parent = btn

        btn.MouseButton1Click:Connect(function()
            loadStarterPackConfig(packName)
        end)
    end
end

local loadStarterBtn = addButton(tabSettings, "⚡ Załaduj Starter Pack Cfg", function()
    loadStarterPackConfig(selectedStarterPackName or "Rage StarterPack")
end)
loadStarterBtn.BackgroundColor3 = Color3.fromRGB(42, 34, 24)
loadStarterBtn.TextColor3 = Color3.fromRGB(255, 180, 75)

refreshConfigListUI()
refreshStarterPackListUI()

-- ==================== LOGIKA GRY ====================
local function handleDangerousItems()
    local descendants = {}
    pcall(function() descendants = ws:GetDescendants() end)
    for _, obj in ipairs(descendants) do
        local name = obj.Name:lower()
        if name:find("kill") or name:find("lava") or name:find("death") or name:find("hazard") or name:find("damage") or name:find("chainsaw") or name:find("subspace tripmine") then
            pcall(function()
                if obj:IsA("BasePart") then
                    obj.CFrame = CFrame.new(obj.Position.X, -500, obj.Position.Z)
                    obj.AssemblyLinearVelocity = Vector3.zero
                    obj.AssemblyAngularVelocity = Vector3.zero
                    obj.Anchored = true
                elseif obj:IsA("Model") then
                    local primary = obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")
                    if primary then
                        primary.CFrame = CFrame.new(primary.Position.X, -500, primary.Position.Z)
                        primary.Anchored = true
                    end
                end
            end)
        end
    end
end

task.spawn(function()
    while true do
        handleDangerousItems()
        task.wait(0.6)
    end
end)

task.spawn(function()
    while true do
        task.wait(0.2)
        if env.Config.UndergroundEnabled and not env.Config.RagebotEnabled then
            pcall(function()
                local char = lplr.Character
                if char and char:FindFirstChild("HumanoidRootPart") then
                    local root = char.HumanoidRootPart
                    if root.Position.Y > -20 then
                        root.CFrame = root.CFrame - Vector3.new(0, 4, 0)
                    end
                    root.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
                end
            end)
        end
    end
end)

task.spawn(function()
    while true do
        task.wait(1)
        if not env.Config.RagebotEnabled then continue end
        if FighterController and FighterController.LocalFighter then
            pcall(function() FighterController.LocalFighter:EquipItem(getSlotNumber()) end)
        end
    end
end)

local character = lplr.Character
local humanoidRootPart = character and character:FindFirstChild("HumanoidRootPart")

task.spawn(function()
    if not character then
        character = lplr.CharacterAdded:Wait()
    end
    humanoidRootPart = character:FindFirstChild("HumanoidRootPart") or character:WaitForChild("HumanoidRootPart", 15)
end)

lplr.CharacterAdded:Connect(function(newChar)
    character = newChar
    activeAnimationTrack = nil
    disabledAnimateScript = nil
    task.spawn(function()
        humanoidRootPart = newChar:FindFirstChild("HumanoidRootPart") or newChar:WaitForChild("HumanoidRootPart", 15)
        if env.Config.RagebotEnabled then
            task.wait(0.2)
            setCharacterInvisible(true)
        end
        if env.Config.ThirdPersonEnabled then
            task.wait(0.2)
            applyThirdPerson(true)
        end
        if env.Config.ChinaHatEnabled then
            task.wait(0.2)
            applyChinaHat(true)
        end
    end)
end)

local deflecting = {}
plrs.PlayerRemoving:Connect(function(player) deflecting[player] = nil end)

local function updateDeflection()
    if not FighterController or not FighterController.Objects then return end
    for _, fighterObj in FighterController.Objects do
        local player = fighterObj.Player
        if not player then continue end
        if not fighterObj.Entity or not fighterObj.Entity:IsAlive() or fighterObj:Get("IsSpectating") then
            deflecting[player] = false
            continue
        end
        local equipped = fighterObj.EquippedItem
        local itemName = equipped and equipped.ViewModel and equipped.ViewModel.Name or ""
        local isDeflecting = (itemName == "Katana" or itemName == "Chainsaw") and (equipped._attack_cooldown and equipped._attack_cooldown > tick()) or false
        deflecting[player] = isDeflecting
    end
end

local function isEnemy(player)
    if player == lplr then return false end
    if SpectateController then
        local duel = SpectateController.CurrentDuelSubject
        local localDueler = duel and duel:GetDueler(lplr)
        local localTeam = localDueler and localDueler:Get("TeamID") or nil
        if localTeam and duel and duel.Duelers then
            for _, dueler in duel.Duelers do
                if dueler.Player == player then
                    return dueler:Get("TeamID") ~= localTeam
                end
            end
        end
    end
    local pTeam = player:GetAttribute("TeamID")
    local lTeam = lplr:GetAttribute("TeamID")
    if pTeam and lTeam then return pTeam ~= lTeam end
    return true
end

local function getClosestTarget()
    local char = lplr.Character
    if not char then return nil, nil, nil end
    local myRoot = char:FindFirstChild("HumanoidRootPart")
    if not myRoot then return nil, nil, nil end

    local closestPlayer, closestRoot, closestHead = nil, nil, nil
    local closestDist = math.huge
    for _, player in plrs:GetPlayers() do
        if not isEnemy(player) then continue end
        local pChar = player.Character
        if not pChar then continue end
        local pRoot = pChar:FindFirstChild("HumanoidRootPart")
        local pHead = pChar:FindFirstChild("Head")
        local pHum = pChar:FindFirstChildWhichIsA("Humanoid")
        if not (pRoot and pHead and pHum) then continue end
        local dist = (myRoot.Position - pRoot.Position).Magnitude
        if dist < closestDist then
            closestDist = dist
            closestPlayer = player
            closestRoot = pRoot
            closestHead = pHead
        end
    end
    return closestPlayer, closestRoot, closestHead
end

local lastFire = 0
local voidCycleStart = 0
local voidStage = 0
local lastRageState = false

runS.Heartbeat:Connect(function()
    local rageActive = env.Config.RagebotEnabled
    local voidspamActive = rageActive and env.Config.VoidspamEnabled

    if rageActive and not lastRageState then
        voidCycleStart = tick()
        voidStage = 0
    elseif not rageActive then
        voidStage = 0
        currentPhaseText = "IDLE"
    end
    lastRageState = rageActive

    if lplr.Character and lplr.Character:FindFirstChild("HumanoidRootPart") then
        local myRootPart = lplr.Character.HumanoidRootPart
        if myRootPart.Position.Y < -40 and not env.Config.UndergroundEnabled and not rageActive then
            myRootPart.CFrame = CFrame.new(myRootPart.Position.X, 50, myRootPart.Position.Z)
            myRootPart.AssemblyLinearVelocity = Vector3.zero
        end
    end

    if not rageActive then
        currentRageTargetName = nil
        updateRagebotStatusHUD()
        return
    end

    setCharacterInvisible(true)

    updateDeflection()
    local targetPlayer, targetRoot, targetHead = getClosestTarget()
    currentRageTargetName = targetPlayer and (targetPlayer.DisplayName or targetPlayer.Name) or nil

    local desyncCF = nil
    local aaYaw = env.Config.AntiAimEnabled and getAntiAimAngle() or 0

    if targetPlayer and targetRoot and targetHead then
        local pHum = targetPlayer.Character and targetPlayer.Character:FindFirstChildWhichIsA("Humanoid")
        local isTargetDead = (not pHum or pHum.Health <= 0 or pHum.Health <= -150)

        if isTargetDead then
            local dropPos = targetRoot.Position + Vector3.new(0, env.Config.DeathDropThreshold, 0)
            desyncCF = CFrame.new(dropPos) * CFrame.Angles(0, aaYaw, 0)
        else
            local targetPos = targetRoot.Position
            if env.Config.RandomTeleport then
                local angle = math.random() * math.pi * 2
                local radius = math.random(env.Config.MinTeleportRadius * 10, env.Config.MaxTeleportRadius * 10) / 10
                local height = math.random(env.Config.HeightOffsetMin * 10, env.Config.HeightOffsetMax * 10) / 10
                local randomOffset = Vector3.new(math.cos(angle) * radius, height, math.sin(angle) * radius)
                targetPos = targetRoot.Position + randomOffset
            else
                local behindOffset = Vector3.new(0, 0, env.Config.BehindDistance)
                targetPos = targetRoot.CFrame:PointToWorldSpace(behindOffset)
            end

            desyncCF = CFrame.lookAt(targetPos, targetHead.Position) * CFrame.Angles(math.rad(180), aaYaw, 0)
        end
    else
        local myRoot = lplr.Character and lplr.Character:FindFirstChild("HumanoidRootPart")
        if myRoot then desyncCF = myRoot.CFrame * CFrame.Angles(0, aaYaw, 0) end
    end

    local effectiveCF = desyncCF
    local canAttackThisFrame = true

    if rageActive then
        local stepDuration = math.clamp(tonumber(env.Config.TimeInVoid) or 0.5, 0.1, 5)
        local peekDuration = math.clamp(tonumber(env.Config.RagebotAttackTime) or 0.25, 0.1, 5)
        local elapsed = tick() - voidCycleStart
        local basePos = (desyncCF and desyncCF.Position) or (lplr.Character and lplr.Character:FindFirstChild("HumanoidRootPart") and lplr.Character.HumanoidRootPart.Position) or Vector3.zero

        if voidspamActive then
            if voidStage == 0 then
                effectiveCF = CFrame.new(basePos.X, env.Config.VoidNegY, basePos.Z) * CFrame.Angles(0, aaYaw, 0)
                currentPhaseText = "VOID -10T"
                canAttackThisFrame = false
                if elapsed >= stepDuration then
                    voidStage = 1
                    voidCycleStart = tick()
                end
            elseif voidStage == 1 then
                effectiveCF = CFrame.new(basePos.X, env.Config.VoidPosY, basePos.Z) * CFrame.Angles(0, aaYaw, 0)
                currentPhaseText = "VOID +100B"
                canAttackThisFrame = false
                if elapsed >= stepDuration then
                    voidStage = 2
                    voidCycleStart = tick()
                end
            else
                effectiveCF = desyncCF
                currentPhaseText = "ATTACKING"
                canAttackThisFrame = true
                if elapsed >= peekDuration then
                    voidStage = 0
                    voidCycleStart = tick()
                end
            end
        else
            effectiveCF = desyncCF
            currentPhaseText = "ATTACKING"
            canAttackThisFrame = true
            if elapsed >= peekDuration then
                voidCycleStart = tick()
            end
        end
    end

    updateRagebotStatusHUD()

    if effectiveCF and lplr.Character then
        local myRoot = lplr.Character:FindFirstChild("HumanoidRootPart")
        if myRoot then
            pcall(function()
                myRoot.CFrame = effectiveCF
            end)
        end
    end

    if not canAttackThisFrame then return end
    if not targetPlayer or not targetHead or not targetRoot then return end
    local pHum = targetPlayer.Character and targetPlayer.Character:FindFirstChildWhichIsA("Humanoid")
    if not pHum or pHum.Health <= 0 or pHum.Health <= -150 then return end
    if deflecting[targetPlayer] then return end
    if not lplr.Character or not lplr.Character:FindFirstChild("HumanoidRootPart") then return end
    if not FighterController or not FighterController.LocalFighter then return end
    local item = FighterController.LocalFighter.EquippedItem
    if not item then return end
    if tick() - lastFire < env.Config.FireRate then return end
    lastFire = tick()

    pcall(function()
        if not util or not enum then return end
        local originPos = (desyncCF and desyncCF.Position) or targetRoot.Position
        local targetPos = targetHead.Position
        local aimCF = CFrame.lookAt(originPos, targetPos)
        local targetCF = targetHead.CFrame
        local randomOffset = Vector3.new((math.random() - 0.5) * 0.04, (math.random() - 0.5) * 0.04, (math.random() - 0.5) * 0.04)
        local aimedPos = targetPos + randomOffset
        local objSpaceHeadOffset = targetHead.CFrame:ToObjectSpace(CFrame.new(aimedPos))
        local cameradata = {}

        cameradata[string.char(1)] = {
            [string.char(0)] = util:EncodeCFrame(aimCF),
            [string.char(1)] = util:EncodeCFrame(targetCF),
            [string.char(2)] = targetHead,
            [string.char(3)] = util:EncodeCFrame(objSpaceHeadOffset)
        }
        repS.Remotes.Replication.Fighter.UseItem:FireServer(
            item:Get("ObjectID"),
            enum:ToEnum("StartShooting"),
            cameradata,
            nil
        )
    end)
end)

-- Triggerbot uniwersalny (działa na PC przez mouse1click oraz na Mobile przez Raycast z kamery + Activate)
local lastTriggerShot = 0
runS.RenderStepped:Connect(function()
    if not env.Config.TriggerbotEnabled then return end
    if tick() - lastTriggerShot < 0.04 then return end
    pcall(function()
        local enemyChar = nil
        local cam = ws.CurrentCamera
        if cam then
            local params = RaycastParams.new()
            params.FilterType = Enum.RaycastFilterType.Exclude
            if lplr.Character then
                params.FilterDescendantsInstances = { lplr.Character }
            end
            local result = ws:Raycast(cam.CFrame.Position, cam.CFrame.LookVector * 1000, params)
            if result and result.Instance then
                enemyChar = result.Instance:FindFirstAncestorOfClass("Model")
            end
        end

        if enemyChar then
            local enemyPlr = plrs:GetPlayerFromCharacter(enemyChar)
            if enemyPlr and enemyPlr ~= lplr and isEnemy(enemyPlr) then
                local hum = enemyChar:FindFirstChildOfClass("Humanoid")
                if hum and hum.Health > 0 then
                    lastTriggerShot = tick()
                    if typeof(mouse1click) == "function" then
                        mouse1click()
                    elseif lplr.Character then
                        local tool = lplr.Character:FindFirstChildOfClass("Tool")
                        if tool then
                            tool:Activate()
                        end
                    end
                end
            end
        end
    end)
end)

print("YorozLua Hub - Full PC + Mobile Support + Clean Config List + Starter Pack Cfg + Fixed CFG Load + RMB Keybind + Smooth Drag + CFG Animations Save załadowany!")
