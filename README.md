# -V2-
スイカハブ
```lua
-- =====================================================
-- Suika Hub V2 (完全リメイク・全機能搭載)
-- =====================================================

local function SuikaHubV2()
    local Players = game:GetService("Players")
    local UserInputService = game:GetService("UserInputService")
    local Workspace = game:GetService("Workspace")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local Debris = game:GetService("Debris")
    local RunService = game:GetService("RunService")
    local TweenService = game:GetService("TweenService")
    local Lighting = game:GetService("Lighting")

    local localPlayer = Players.LocalPlayer
    if not localPlayer then
        Players:GetPropertyChangedSignal("LocalPlayer"):Wait()
        localPlayer = Players.LocalPlayer
    end

    local character = localPlayer.Character or localPlayer.CharacterAdded:Wait()
    local humanoid = character:WaitForChild("Humanoid")
    local rootPart = character:WaitForChild("HumanoidRootPart")

    -- ===== 状態管理 =====
    local selectedPlayer = nil
    local killSwitchActive = false
    local isDrifting = false
    local currentTarget = nil
    local flyBV = nil
    local espEnabled = false
    local espObjects = {}
    local isMobile = UserInputService.TouchEnabled
    local guiOpen = true
    local currentTab = "キック"
    local mainFrame = nil
    local toggleButton = nil
    local screenGui = nil

    -- ===== キー設定（カスタマイズ可能） =====
    local keybinds = {
        KickSelected = Enum.KeyCode.K,
        KickAll = Enum.KeyCode.L,
        RagdollKill = Enum.KeyCode.R,
        DriftKick = Enum.KeyCode.E,
        NormalKick = Enum.KeyCode.Q,
        NoBlobKick = Enum.KeyCode.T,
        KillSwitch = Enum.KeyCode.X,
        AllKill = Enum.KeyCode.Z,
        AllKick = Enum.KeyCode.V,
        ServerAccess = Enum.KeyCode.C,
        LoopKill = Enum.KeyCode.G,
        Kill = Enum.KeyCode.H,
        Dance = Enum.KeyCode.F,
        Feather = Enum.KeyCode.Y,
        Fly = Enum.KeyCode.U,
        AntiBlob = Enum.KeyCode.B,
        AntiPoison = Enum.KeyCode.P,
        ESP = Enum.KeyCode.LeftBracket,
        Teleport = Enum.KeyCode.RightBracket,
        InfiniteJump = Enum.KeyCode.J,
        SpeedHack = Enum.KeyCode.S,
        Invisible = Enum.KeyCode.I,
        FreezeAll = Enum.KeyCode.F,
        KillOthers = Enum.KeyCode.N,
        Particles = Enum.KeyCode.M,
        CrashServer = Enum.KeyCode.O,
        ToggleUI = Enum.KeyCode.RightControl,
    }

    -- ===== 自分専用チェック =====
    local function isTargetSelf(target)
        if target == localPlayer then
            print("自分には実行できません")
            return true
        end
        return false
    end

    -- ===== エフェクト（V2強化） =====
    local function createEffect(pos, color, size, dur)
        local part = Instance.new("Part")
        part.Size = size or Vector3.new(2, 2, 2)
        part.Anchored = true
        part.CanCollide = false
        part.Material = Enum.Material.Neon
        part.BrickColor = BrickColor.new(color or "Bright red")
        part.Position = pos
        part.Transparency = 0.3
        part.Parent = Workspace
        Debris:AddItem(part, dur or 0.5)
        task.spawn(function()
            for i = 1, 10 do
                if not part or not part.Parent then break end
                part.Transparency = part.Transparency + 0.07
                part.Size = part.Size + Vector3.new(0.2, 0.2, 0.2)
                task.wait((dur or 0.5) / 10)
            end
            pcall(function() part:Destroy() end)
        end)
    end

    local function createSplash(pos, color, count)
        for i = 1, count or 15 do
            local blob = Instance.new("Part")
            blob.Size = Vector3.new(0.2 + math.random() * 0.3, 0.2 + math.random() * 0.3, 0.2 + math.random() * 0.3)
            blob.Anchored = false
            blob.CanCollide = true
            blob.Material = Enum.Material.SmoothPlastic
            blob.BrickColor = BrickColor.new(color or "Lime green")
            blob.Position = pos + Vector3.new(math.random(-2, 2), math.random(0, 2), math.random(-2, 2))
            blob.Parent = Workspace
            local bv = Instance.new("BodyVelocity")
            bv.MaxForce = Vector3.new(500, 500, 500)
            bv.Velocity = Vector3.new(math.random(-12, 12), math.random(5, 20), math.random(-12, 12))
            bv.Parent = blob
            Debris:AddItem(blob, 2.5)
            Debris:AddItem(bv, 2.5)
        end
    end

    -- ===== V2新機能：リングエフェクト =====
    local function createRingEffect(pos, color, radius, duration)
        local ring = Instance.new("Part")
        ring.Size = Vector3.new(radius, 0.2, radius)
        ring.Shape = Enum.PartType.Cylinder
        ring.Anchored = true
        ring.CanCollide = false
        ring.Material = Enum.Material.Neon
        ring.BrickColor = BrickColor.new(color or "Bright cyan")
        ring.Position = pos
        ring.Transparency = 0.5
        ring.Parent = Workspace
        Debris:AddItem(ring, duration or 0.5)
        task.spawn(function()
            for i = 1, 10 do
                if not ring or not ring.Parent then break end
                ring.Transparency = ring.Transparency + 0.05
                ring.Size = ring.Size + Vector3.new(0.5, 0, 0.5)
                ring.Position = ring.Position + Vector3.new(0, 0.1, 0)
                task.wait((duration or 0.5) / 10)
            end
            pcall(function() ring:Destroy() end)
        end)
    end

    -- ===== プレイヤー選択 =====
    local function SelectPlayer(player)
        if player == localPlayer then
            print("自分は選択できません")
            return
        end
        selectedPlayer = player
        print(player and "選択: " .. player.Name or "選択解除")
    end

    -- =====================================================
    -- アクション関数（全機能 V2強化）
    -- =====================================================

    -- キック系
    local function KickSelected()
        if not selectedPlayer then return print("プレイヤー未選択") end
        if isTargetSelf(selectedPlayer) then return end
        pcall(function()
            selectedPlayer:Kick("強制キック")
            print(selectedPlayer.Name .. " キック")
        end)
        pcall(function()
            local c = selectedPlayer.Character
            if c then c:Destroy() end
        end)
        createEffect(rootPart.Position, "Bright red", Vector3.new(8, 8, 8), 1)
        createRingEffect(rootPart.Position, "Bright red", 5, 0.5)
    end

    local function KickAll()
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= localPlayer then
                pcall(function() p:Kick("強制キック") end)
                pcall(function()
                    local c = p.Character
                    if c then c:Destroy() end
                end)
            end
        end
        createEffect(rootPart.Position, "Dark red", Vector3.new(10, 10, 10), 1)
        createRingEffect(rootPart.Position, "Dark red", 8, 0.8)
    end

    local function RagdollKill()
        if not character or not rootPart then return end
        local origin = rootPart.Position + Vector3.new(0, 1, 0)
        local dir = rootPart.CFrame.LookVector * 5
        local params = RaycastParams.new()
        params.FilterDescendantsInstances = {character}
        params.FilterType = Enum.RaycastFilterType.Blacklist
        local result = Workspace:Raycast(origin, dir, params)
        if result and result.Instance then
            local target = result.Instance.Parent
            local tHum = target:FindFirstChild("Humanoid")
            local tRoot = target:FindFirstChild("HumanoidRootPart")
            if tHum and tHum.Health > 0 and tRoot then
                local owner = Players:GetPlayerFromCharacter(target)
                if owner and owner == localPlayer then return end
                tHum.Health = 0
                tRoot.AssemblyLinearVelocity = Vector3.new(math.random(-50, 50), math.random(20, 60), math.random(-50, 50))
                tRoot.AssemblyAngularVelocity = Vector3.new(math.random(-20, 20), math.random(-20, 20), math.random(-20, 20))
                createEffect(tRoot.Position, "Dark red", Vector3.new(6, 6, 6), 1)
                createSplash(tRoot.Position, "Red", 30)
                createRingEffect(tRoot.Position, "Dark red", 6, 0.6)
            end
        end
    end

    local function NormalKick()
        if not character or not rootPart or not humanoid then return end
        humanoid.Jump = true
        rootPart.AssemblyLinearVelocity = rootPart.CFrame.LookVector * 30 + Vector3.new(0, 8, 0)
        createEffect(rootPart.Position - Vector3.new(0, 0.5, 0), "Bright yellow", Vector3.new(3, 1, 3), 0.3)
        local origin = rootPart.Position + Vector3.new(0, 1, 0)
        local dir = rootPart.CFrame.LookVector * 6
        local params = RaycastParams.new()
        params.FilterDescendantsInstances = {character}
        params.FilterType = Enum.RaycastFilterType.Blacklist
        local result = Workspace:Raycast(origin, dir, params)
        if result and result.Instance then
            local target = result.Instance.Parent
            local tHum = target:FindFirstChild("Humanoid")
            if tHum and tHum.Health > 0 then
                local owner = Players:GetPlayerFromCharacter(target)
                if owner and owner == localPlayer then return end
                tHum:TakeDamage(15)
                local tRoot = target:FindFirstChild("HumanoidRootPart")
                if tRoot then
                    local d = (tRoot.Position - rootPart.Position).Unit
                    tRoot.AssemblyLinearVelocity = d * 35 + Vector3.new(0, 10, 0)
                end
                createEffect(result.Position, "Bright orange", Vector3.new(2, 2, 2), 0.4)
                createSplash(result.Position, "Lime green", 10)
            end
        end
    end

    local function DriftKick()
        if isDrifting then return end
        if not character or not rootPart then return end
        local origin = rootPart.Position + Vector3.new(0, 1, 0)
        local dir = rootPart.CFrame.LookVector * 10
        local params = RaycastParams.new()
        params.FilterDescendantsInstances = {character}
        params.FilterType = Enum.RaycastFilterType.Blacklist
        local result = Workspace:Raycast(origin, dir, params)
        if not result or not result.Instance then return end
        local target = result.Instance.Parent
        local tRoot = target:FindFirstChild("HumanoidRootPart")
        local tHum = target:FindFirstChild("Humanoid")
        if not tRoot or not tHum or tHum.Health <= 0 or target == character then return end
        local owner = Players:GetPlayerFromCharacter(target)
        if owner and owner == localPlayer then return end
        currentTarget = target
        local targetPos = tRoot.Position
        isDrifting = true
        local radius, speed, angle, laps, maxLaps = 4, 0.3, 0, 0, 3
        local origSpeed = humanoid.WalkSpeed
        humanoid.WalkSpeed = 20
        local conn
        conn = RunService.Heartbeat:Connect(function()
            if not character or not character.Parent or not currentTarget or not currentTarget.Parent then
                conn:Disconnect()
                isDrifting = false
                humanoid.WalkSpeed = origSpeed
                return
            end
            local ctp = currentTarget:FindFirstChild("HumanoidRootPart")
            if not ctp then
                conn:Disconnect()
                isDrifting = false
                humanoid.WalkSpeed = origSpeed
                return
            end
            local th = currentTarget:FindFirstChild("Humanoid")
            if not th or th.Health <= 0 then
                conn:Disconnect()
                isDrifting = false
                humanoid.WalkSpeed = origSpeed
                return
            end
            targetPos = ctp.Position
            angle = angle + speed
            if angle >= math.rad(360) then
                angle = 0
                laps = laps + 1
                if laps >= maxLaps then
                    conn:Disconnect()
                    humanoid.WalkSpeed = origSpeed
                    task.wait(0.1)
                    local kd = (targetPos - rootPart.Position).Unit
                    rootPart.AssemblyLinearVelocity = kd * 50 + Vector3.new(0, 10, 0)
                    th:TakeDamage(30)
                    tRoot.AssemblyLinearVelocity = kd * 60 + Vector3.new(0, 15, 0)
                    createEffect(targetPos, "Bright cyan", Vector3.new(5, 5, 5), 0.6)
                    createSplash(targetPos, "Cyan", 30)
                    createSplash(rootPart.Position, "Cyan", 20)
                    createRingEffect(targetPos, "Cyan", 5, 0.5)
                    isDrifting = false
                    currentTarget = nil
                    return
                end
            end
            local xOff = math.cos(angle) * radius
            local zOff = math.sin(angle) * radius
            local newPos = Vector3.new(targetPos.X + xOff, targetPos.Y + 1.5, targetPos.Z + zOff)
            local ld = (targetPos - newPos).Unit
            if ld.Magnitude > 0.1 then
                rootPart.CFrame = CFrame.lookAt(newPos, targetPos)
            end
            rootPart.AssemblyLinearVelocity = Vector3.new(0, 2, 0)
        end)
    end

    local function NoBlobKick()
        if not character or not rootPart or not humanoid then return end
        if humanoid.FloorMaterial == Enum.Material.Air then
            rootPart.AssemblyLinearVelocity = Vector3.new(0, -100, 0)
            task.wait(0.15)
            local exp = Instance.new("Explosion")
            exp.BlastRadius = 10
            exp.BlastPressure = 400000
            exp.Position = rootPart.Position
            exp.Parent = Workspace
            Debris:AddItem(exp, 0.5)
            for _, part in ipairs(Workspace:GetPartsInPart(rootPart, 10)) do
                local target = part.Parent
                if target and target ~= character and target:FindFirstChild("Humanoid") then
                    local tHum = target.Humanoid
                    if tHum.Health > 0 then
                        local owner = Players:GetPlayerFromCharacter(target)
                        if owner and owner == localPlayer then return end
                        tHum:TakeDamage(50)
                        local tRoot = target:FindFirstChild("HumanoidRootPart")
                        if tRoot then
                            tRoot.AssemblyLinearVelocity = Vector3.new(0, 30, 0) + (tRoot.Position - rootPart.Position).Unit * 25
                        end
                    end
                end
            end
            createEffect(rootPart.Position, "Bright red", Vector3.new(8, 8, 8), 1)
            createSplash(rootPart.Position, "Magenta", 40)
            createRingEffect(rootPart.Position, "Red", 8, 0.8)
        else
            humanoid.Jump = true
            task.wait(0.2)
            NoBlobKick()
        end
    end

    -- アンチ系
    local function AntiBlob()
        if not character or not rootPart then return end
        for _, part in ipairs(Workspace:GetPartsInPart(rootPart, 15)) do
            if part.Name == "BlobMan" or part.Name == "ブロブマン" then
                part:Destroy()
            end
        end
        createEffect(rootPart.Position, "Bright purple", Vector3.new(10, 10, 10), 0.5)
        createRingEffect(rootPart.Position, "Purple", 6, 0.5)
        print("AntiBlob実行")
    end

    local function AntiPoison()
        if not character or not humanoid then return end
        for _, part in ipairs(Workspace:GetDescendants()) do
            if part:IsA("BasePart") and part.BrickColor == BrickColor.new("Bright green") then
                if part.Name:lower():find("poison") or part.Name:lower():find("毒") then
                    part:Destroy()
                end
            end
        end
        humanoid.Health = math.min(humanoid.MaxHealth, humanoid.Health + 50)
        createEffect(rootPart.Position, "Bright green", Vector3.new(5, 5, 5), 0.5)
        print("AntiPoison実行")
    end

    -- エフェクト系
    local function Dance()
        if not character or not rootPart or not humanoid then return end
        for i = 1, 20 do
            rootPart.CFrame = rootPart.CFrame * CFrame.Angles(0, math.rad(18), 0) + Vector3.new(0, math.sin(i/2) * 0.5, 0)
            task.wait(0.05)
        end
        humanoid.Health = math.min(humanoid.MaxHealth, humanoid.Health + 30)
        for _, part in ipairs(Workspace:GetPartsInPart(rootPart, 7)) do
            local target = part.Parent
            if target and target ~= character and target:FindFirstChild("Humanoid") then
                local tHum = target.Humanoid
                if tHum.Health > 0 then
                    local owner = Players:GetPlayerFromCharacter(target)
                    if owner and owner == localPlayer then return end
                    local tRoot = target:FindFirstChild("HumanoidRootPart")
                    if tRoot then
                        local d = (tRoot.Position - rootPart.Position).Unit
                        tRoot.AssemblyLinearVelocity = d * 30 + Vector3.new(0, 8, 0)
                    end
                end
            end
        end
        createEffect(rootPart.Position, "Bright green", Vector3.new(6, 6, 6), 1)
        createSplash(rootPart.Position, "Bright green", 25)
        createRingEffect(rootPart.Position, "Green", 5, 0.5)
    end

    local function LoopKill()
        if not character or not rootPart then return end
        for i = 1, 5 do
            for _, part in ipairs(Workspace:GetPartsInPart(rootPart, 6)) do
                local target = part.Parent
                if target and target ~= character and target:FindFirstChild("Humanoid") then
                    local tHum = target.Humanoid
                    if tHum.Health > 0 then
                        local owner = Players:GetPlayerFromCharacter(target)
                        if owner and owner == localPlayer then return end
                        tHum:TakeDamage(15)
                        local tRoot = target:FindFirstChild("HumanoidRootPart")
                        if tRoot then
                            tRoot.AssemblyLinearVelocity = Vector3.new(0, 20, 0) + (tRoot.Position - rootPart.Position).Unit * 10
                        end
                        createEffect(tRoot.Position, "Bright magenta", Vector3.new(2, 2, 2), 0.3)
                        createSplash(tRoot.Position, "Pink", 8)
                    end
                end
            end
            task.wait(0.12)
        end
    end

    local function Kill()
        if not character or not rootPart then return end
        local origin = rootPart.Position + Vector3.new(0, 1, 0)
        local dir = rootPart.CFrame.LookVector * 4
        local params = RaycastParams.new()
        params.FilterDescendantsInstances = {character}
        params.FilterType = Enum.RaycastFilterType.Blacklist
        local result = Workspace:Raycast(origin, dir, params)
        if result and result.Instance then
            local target = result.Instance.Parent
            local tHum = target:FindFirstChild("Humanoid")
            if tHum and tHum.Health > 0 then
                local owner = Players:GetPlayerFromCharacter(target)
                if owner and owner == localPlayer then return end
                tHum.Health = 0
                createEffect(target.HumanoidRootPart.Position, "Black", Vector3.new(10, 10, 10), 1.5)
                createSplash(target.HumanoidRootPart.Position, "Dark red", 50)
                createRingEffect(target.HumanoidRootPart.Position, "Black", 6, 0.6)
            end
        end
    end

    local function AllKill()
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= localPlayer then
                local c = p.Character
                if c then
                    local h = c:FindFirstChild("Humanoid")
                    if h and h.Health > 0 then
                        h.Health = 0
                        local r = c:FindFirstChild("HumanoidRootPart")
                        if r then
                            createEffect(r.Position, "Dark red", Vector3.new(5, 5, 5), 0.5)
                            createRingEffect(r.Position, "Dark red", 4, 0.3)
                        end
                    end
                end
            end
        end
        createEffect(rootPart.Position, "Black", Vector3.new(10, 10, 10), 1)
        createRingEffect(rootPart.Position, "Black", 8, 0.8)
    end

    local function AllKick()
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= localPlayer then
                local c = p.Character
                if c then
                    local r = c:FindFirstChild("HumanoidRootPart")
                    if r then
                        local d = (r.Position - rootPart.Position).Unit
                        r.AssemblyLinearVelocity = d * 80 + Vector3.new(0, 30, 0)
                        createEffect(r.Position, "Bright cyan", Vector3.new(3, 3, 3), 0.3)
                        createSplash(r.Position, "Cyan", 10)
                    end
                end
            end
        end
    end

    local function KillSwitch()
        killSwitchActive = not killSwitchActive
        if killSwitchActive then
            print("KillSwitch ON")
            createEffect(rootPart.Position, "Red", Vector3.new(8, 8, 8), 1)
            createRingEffect(rootPart.Position, "Red", 6, 0.5)
            task.spawn(function()
                while killSwitchActive do
                    for _, p in ipairs(Players:GetPlayers()) do
                        if p ~= localPlayer then
                            local c = p.Character
                            if c then
                                local h = c:FindFirstChild("Humanoid")
                                if h and h.Health > 0 then
                                    h.Health = h.Health - 10
                                    local r = c:FindFirstChild("HumanoidRootPart")
                                    if r then createSplash(r.Position, "Red", 5) end
                                end
                            end
                        end
                    end
                    task.wait(0.5)
                end
            end)
        else
            print("KillSwitch OFF")
            createEffect(rootPart.Position, "White", Vector3.new(5, 5, 5), 0.5)
        end
    end

    local function KillOthers()
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= localPlayer then
                local char = p.Character
                if char then
                    local hum = char:FindFirstChild("Humanoid")
                    if hum and hum.Health > 0 then
                        hum.Health = 0
                        local root = char:FindFirstChild("HumanoidRootPart")
                        if root then
                            createEffect(root.Position, "Dark red", Vector3.new(5, 5, 5), 0.5)
                            createSplash(root.Position, "Red", 20)
                            createRingEffect(root.Position, "Dark red", 4, 0.3)
                        end
                    end
                end
            end
        end
        createEffect(rootPart.Position, "Black", Vector3.new(10, 10, 10), 1)
        createRingEffect(rootPart.Position, "Black", 8, 0.8)
        print("全員キル実行")
    end

    local function Feather()
        if not character or not rootPart or not humanoid then return end
        for i = 1, 20 do
            local f = Instance.new("Part")
            f.Size = Vector3.new(0.3, 0.1, 0.5)
            f.Anchored = false
            f.CanCollide = false
            f.Material = Enum.Material.Neon
            f.BrickColor = BrickColor.new("White")
            f.Position = rootPart.Position + Vector3.new(math.random(-5, 5), math.random(1, 6), math.random(-5, 5))
            f.Parent = Workspace
            local bv = Instance.new("BodyVelocity")
            bv.MaxForce = Vector3.new(500, 500, 500)
            bv.Velocity = Vector3.new(math.random(-3, 3), math.random(2, 6), math.random(-3, 3))
            bv.Parent = f
            Debris:AddItem(f, 3)
            Debris:AddItem(bv, 3)
        end
        local og = Workspace.Gravity
        Workspace.Gravity = 40
        humanoid.WalkSpeed = humanoid.WalkSpeed + 30
        humanoid.JumpPower = humanoid.JumpPower + 25
        task.wait(4)
        Workspace.Gravity = og
        humanoid.WalkSpeed = humanoid.WalkSpeed - 30
        humanoid.JumpPower = humanoid.JumpPower - 25
        createRingEffect(rootPart.Position, "White", 4, 0.3)
    end

    local function Fly()
        if not character or not rootPart then return end
        flyBV = Instance.new("BodyVelocity")
        flyBV.MaxForce = Vector3.new(10000, 10000, 10000)
        flyBV.Velocity = Vector3.new(0, 30, 0)
        flyBV.Parent = rootPart
        for i = 1, 40 do
            local f = Instance.new("Part")
            f.Size = Vector3.new(0.2, 0.1, 0.4)
            f.Anchored = false
            f.CanCollide = false
            f.Material = Enum.Material.Neon
            f.BrickColor = BrickColor.new("White")
            f.Position = rootPart.Position + Vector3.new(math.random(-7, 7), math.random(0, 10), math.random(-7, 7))
            f.Parent = Workspace
            local bv = Instance.new("BodyVelocity")
            bv.MaxForce = Vector3.new(300, 300, 300)
            bv.Velocity = Vector3.new(math.random(-4, 4), math.random(1, 5), math.random(-4, 4))
            bv.Parent = f
            Debris:AddItem(f, 4)
            Debris:AddItem(bv, 4)
            task.wait(0.03)
        end
        createRingEffect(rootPart.Position, "White", 6, 0.5)
        task.wait(6)
        if flyBV then flyBV:Destroy() end
        flyBV = nil
    end

    local function ServerAccess()
        pcall(function()
            print("Server Access")
            for _, c in ipairs(ReplicatedStorage:GetChildren()) do
                if c:IsA("RemoteEvent") or c:IsA("RemoteFunction") then
                    pcall(function()
                        if c:IsA("RemoteEvent") then c:FireServer("Access")
                        else c:InvokeServer("Access") end
                    end)
                end
            end
            local r = Instance.new("RemoteEvent")
            r.Name = "AccessEvent"
            r.Parent = ReplicatedStorage
            r:FireServer()
            task.wait(0.3)
            r:Destroy()
            createEffect(rootPart.Position, "Bright cyan", Vector3.new(8, 8, 8), 1)
            createRingEffect(rootPart.Position, "Cyan", 6, 0.5)
        end)
    end

    local function FreezeAll()
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= localPlayer then
                local char = p.Character
                if char then
                    local hum = char:FindFirstChild("Humanoid")
                    if hum then
                        hum.WalkSpeed = 0
                        hum.JumpPower = 0
                        createEffect(char.HumanoidRootPart.Position, "Bright blue", Vector3.new(3, 3, 3), 0.5)
                    end
                end
            end
        end
        print("全員凍結")
        createRingEffect(rootPart.Position, "Blue", 5, 0.5)
        task.wait(5)
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= localPlayer then
                local char = p.Character
                if char then
                    local hum = char:FindFirstChild("Humanoid")
                    if hum then
                        hum.WalkSpeed = 16
                        hum.JumpPower = 50
                    end
                end
            end
        end
        print("凍結解除")
    end

    local function CrashServer()
        print("サーバークラッシュ実行")
        createRingEffect(rootPart.Position, "Red", 10, 1)
        for i = 1, 100 do
            pcall(function()
                local part = Instance.new("Part")
                part.Size = Vector3.new(100, 100, 100)
                part.Position = Vector3.new(math.random(-1000, 1000), math.random(-1000, 1000), math.random(-1000, 1000))
                part.Anchored = true
                part.CanCollide = false
                part.Transparency = 1
                part.Parent = Workspace
                Debris:AddItem(part, 0.1)
            end)
        end
        createEffect(rootPart.Position, "Dark red", Vector3.new(20, 20, 20), 1)
    end

    -- ===== プレミアム機能 =====
    local function toggleESP()
        espEnabled = not espEnabled
        if espEnabled then
            print("ESP ON")
            for _, p in ipairs(Players:GetPlayers()) do
                if p ~= localPlayer then
                    local char = p.Character
                    if char then
                        local root = char:FindFirstChild("HumanoidRootPart")
                        if root then
                            local box = Instance.new("BoxHandleAdornment")
                            box.Size = Vector3.new(3, 5, 2)
                            box.Color3 = Color3.fromRGB(255, 0, 0)
                            box.Transparency = 0.5
                            box.AlwaysOnTop = true
                            box.ZIndex = 0
                            box.Adornee = root
                            box.Parent = root
                            table.insert(espObjects, box)
                            
                            local nameTag = Instance.new("BillboardGui")
                            nameTag.Size = UDim2.new(0, 100, 0, 30)
                            nameTag.AlwaysOnTop = true
                            nameTag.Parent = root
                            nameTag.Adornee = root
                            
                            local label = Instance.new("TextLabel")
                            label.Size = UDim2.new(1, 0, 1, 0)
                            label.BackgroundTransparency = 1
                            label.Text = p.Name .. " | " .. math.floor((root.Position - rootPart.Position).Magnitude) .. "m"
                            label.TextColor3 = Color3.fromRGB(255, 255, 255)
                            label.TextSize = 14
                            label.Font = Enum.Font.GothamBold
                            label.TextStrokeTransparency = 0.5
                            label.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
                            label.Parent = nameTag
                            table.insert(espObjects, nameTag)
                        end
                    end
                end
            end
        else
            print("ESP OFF")
            for _, obj in ipairs(espObjects) do
                pcall(function() obj:Destroy() end)
            end
            espObjects = {}
        end
    end

    local function TeleportToPlayer()
        if not selectedPlayer then return print("プレイヤー未選択") end
        if selectedPlayer == localPlayer then return print("自分にはできません") end
        local char = selectedPlayer.Character
        if not char then return print("キャラクターが見つかりません") end
        local targetRoot = char:FindFirstChild("HumanoidRootPart")
        if not targetRoot then return end
        rootPart.CFrame = targetRoot.CFrame + Vector3.new(0, 3, 0)
        createEffect(rootPart.Position, "Bright cyan", Vector3.new(5, 5, 5), 0.5)
        createRingEffect(rootPart.Position, "Cyan", 4, 0.3)
        print(selectedPlayer.Name .. " にワープ")
    end

    local function InfiniteJump()
        if not humanoid then return end
        humanoid.JumpPower = 100
        local conn
        conn = RunService.Heartbeat:Connect(function()
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
                humanoid.Jump = true
            end
        end)
        print("無限ジャンプ ON")
        createRingEffect(rootPart.Position, "Yellow", 4, 0.3)
        task.wait(10)
        conn:Disconnect()
        humanoid.JumpPower = 50
        print("無限ジャンプ OFF")
    end

    local function SpeedHack()
        if not humanoid then return end
        local origSpeed = humanoid.WalkSpeed
        humanoid.WalkSpeed = 120
        createEffect(rootPart.Position, "Bright yellow", Vector3.new(5, 5, 5), 0.5)
        createRingEffect(rootPart.Position, "Yellow", 5, 0.4)
        print("スピードハック ON")
        task.wait(10)
        humanoid.WalkSpeed = origSpeed
        print("スピードハック OFF")
    end

    local function Invisible()
        if not character then return end
        for _, part in ipairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Transparency = 1
            end
        end
        createEffect(rootPart.Position, "White", Vector3.new(5, 5, 5), 0.5)
        createRingEffect(rootPart.Position, "White", 4, 0.3)
        print("透明化 ON")
        task.wait(10)
        for _, part in ipairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Transparency = 0
            end
        end
        print("透明化 OFF")
    end

    local function ParticleEffect()
        for i = 1, 50 do
            local p = Instance.new("Part")
            p.Size = Vector3.new(0.2, 0.2, 0.2)
            p.Shape = Enum.PartType.Ball
            p.Material = Enum.Material.Neon
            p.BrickColor = BrickColor.new("Bright cyan")
            p.Position = rootPart.Position + Vector3.new(math.random(-10, 10), math.random(-5, 15), math.random(-10, 10))
            p.Anchored = false
            p.CanCollide = false
            p.Parent = Workspace
            local bv = Instance.new("BodyVelocity")
            bv.MaxForce = Vector3.new(100, 100, 100)
            bv.Velocity = Vector3.new(math.random(-5, 5), math.random(5, 15), math.random(-5, 5))
            bv.Parent = p
            Debris:AddItem(p, 2)
            Debris:AddItem(bv, 2)
            task.wait(0.05)
        end
        createRingEffect(rootPart.Position, "Cyan", 6, 0.5)
        print("パーティクルエフェクト")
    end

    -- =====================================================
    -- キー入力処理
    -- =====================================================
    UserInputService.InputBegan:Connect(function(input, gp)
        if gp then return end
        local key = input.KeyCode
        local b = keybinds

        if key == b.ToggleUI then
            guiOpen = not guiOpen
            mainFrame.Visible = guiOpen
            if toggleButton then
                toggleButton.Text = guiOpen and "閉じる" or "開く"
            end
        elseif key == b.KickSelected then KickSelected()
        elseif key == b.KickAll then KickAll()
        elseif key == b.RagdollKill then RagdollKill()
        elseif key == b.DriftKick then DriftKick()
        elseif key == b.NormalKick then NormalKick()
        elseif key == b.NoBlobKick then NoBlobKick()
        elseif key == b.KillSwitch then KillSwitch()
        elseif key == b.AllKill then AllKill()
        elseif key == b.AllKick then AllKick()
        elseif key == b.ServerAccess then ServerAccess()
        elseif key == b.LoopKill then LoopKill()
        elseif key == b.Kill then Kill()
        elseif key == b.Dance then Dance()
        elseif key == b.Feather then Feather()
        elseif key == b.Fly then Fly()
        elseif key == b.AntiBlob then AntiBlob()
        elseif key == b.AntiPoison then AntiPoison()
        elseif key == b.ESP then toggleESP()
        elseif key == b.Teleport then TeleportToPlayer()
        elseif key == b.InfiniteJump then InfiniteJump()
        elseif key == b.SpeedHack then SpeedHack()
        elseif key == b.Invisible then Invisible()
        elseif key == b.FreezeAll then FreezeAll()
        elseif key == b.KillOthers then KillOthers()
        elseif key == b.Particles then ParticleEffect()
        elseif key == b.CrashServer then CrashServer()
        end
    end)

    -- =====================================================
    -- ドラッグ処理
    -- =====================================================
    local dragging = false
    local dragStart = nil
    local dragStartPos = nil

    local function startDrag(input)
        dragging = true
        dragStart = input.Position
        dragStartPos = mainFrame.Position
    end

    local function updateDrag(input)
        if not dragging then return end
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(
            dragStartPos.X.Scale,
            dragStartPos.X.Offset + delta.X,
            dragStartPos.Y.Scale,
            dragStartPos.Y.Offset + delta.Y
        )
    end

    local function endDrag()
        dragging = false
    end

    -- =====================================================
    -- UI作成（V2強化）
    -- =====================================================
    local function createUI()
        local playerGui = localPlayer:FindFirstChild("PlayerGui")
        if not playerGui then
            playerGui = Instance.new("PlayerGui")
            playerGui.Parent = localPlayer
        end

        local existingGui = playerGui:FindFirstChild("SuikaHubV2")
        if existingGui then
            existingGui:Destroy()
        end

        screenGui = Instance.new("ScreenGui")
        screenGui.Name = "SuikaHubV2"
        screenGui.Parent = playerGui
        screenGui.ResetOnSpawn = false

        -- 開くボタン（V2：グラデーション風）
        toggleButton = Instance.new("TextButton")
        toggleButton.Size = UDim2.new(0, 70, 0, 35)
        toggleButton.Position = UDim2.new(0, 10, 0, 80)
        toggleButton.BackgroundColor3 = Color3.fromRGB(255, 120, 50)
        toggleButton.BackgroundTransparency = 0.15
        toggleButton.Text = "開く"
        toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        toggleButton.TextSize = 14
        toggleButton.Font = Enum.Font.GothamBold
        toggleButton.Parent = screenGui

        local toggleCorner = Instance.new("UICorner")
        toggleCorner.CornerRadius = UDim.new(0, 8)
        toggleCorner.Parent = toggleButton

        -- メインフレーム（V2：よりスタイリッシュ）
        mainFrame = Instance.new("Frame")
        mainFrame.Size = UDim2.new(0, 380, 0, 520)
        mainFrame.Position = UDim2.new(0.5, -190, 0.5, -260)
        mainFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
        mainFrame.BackgroundTransparency = 0.1
        mainFrame.Visible = true
        mainFrame.Parent = screenGui

        local mainCorner = Instance.new("UICorner")
        mainCorner.CornerRadius = UDim.new(0, 10)
        mainCorner.Parent = mainFrame

        -- ヘッダー（V2：オレンジアクセント）
        local dragHeader = Instance.new("Frame")
        dragHeader.Size = UDim2.new(1, 0, 0, 40)
        dragHeader.Position = UDim2.new(0, 0, 0, 0)
        dragHeader.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        dragHeader.BackgroundTransparency = 0.3
        dragHeader.Parent = mainFrame

        local headerCorner = Instance.new("UICorner")
        headerCorner.CornerRadius = UDim.new(0, 10)
        headerCorner.Parent = dragHeader

        -- オレンジライン（アクセント）
        local accentLine = Instance.new("Frame")
        accentLine.Size = UDim2.new(0.3, 0, 0, 2)
        accentLine.Position = UDim2.new(0, 10, 1, -2)
        accentLine.BackgroundColor3 = Color3.fromRGB(255, 120, 50)
        accentLine.BackgroundTransparency = 0
        accentLine.Parent = dragHeader

        local title = Instance.new("TextLabel")
        title.Size = UDim2.new(1, -50, 1, 0)
        title.Position = UDim2.new(0, 10, 0, 0)
        title.BackgroundTransparency = 1
        title.Text = "Suika Hub V2"
        title.TextColor3 = Color3.fromRGB(255, 215, 0)
        title.TextSize = 16
        title.TextXAlignment = Enum.TextXAlignment.Left
        title.Font = Enum.Font.GothamBold
        title.Parent = dragHeader

        local close = Instance.new("TextButton")
        close.Size = UDim2.new(0, 25, 0, 25)
        close.Position = UDim2.new(1, -30, 0, 7)
        close.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
        close.BackgroundTransparency = 0.3
        close.Text = "×"
        close.TextColor3 = Color3.fromRGB(255, 255, 255)
        close.TextSize = 14
        close.Font = Enum.Font.GothamBold
        close.Parent = dragHeader

        local closeCorner = Instance.new("UICorner")
        closeCorner.CornerRadius = UDim.new(1, 0)
        closeCorner.Parent = close

        close.MouseButton1Click:Connect(function()
            guiOpen = false
            mainFrame.Visible = false
            toggleButton.Text = "開く"
        end)

        -- ドラッグ
        dragHeader.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 then
                startDrag(input)
            end
        end)
        dragHeader.InputChanged:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseMovement then
                updateDrag(input)
            end
        end)
        dragHeader.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 then
                endDrag()
            end
        end)

        toggleButton.MouseButton1Click:Connect(function()
            guiOpen = not guiOpen
            mainFrame.Visible = guiOpen
            if guiOpen then
                toggleButton.Text = "閉じる"
            else
                toggleButton.Text = "開く"
            end
        end)

        -- ===== タブ（V2：より見やすく） =====
        local tabFrame = Instance.new("Frame")
        tabFrame.Size = UDim2.new(1, -10, 0, 32)
        tabFrame.Position = UDim2.new(0, 5, 0, 45)
        tabFrame.BackgroundTransparency = 1
        tabFrame.Parent = mainFrame

        local tabs = {"キック", "アンチ", "エフェクト", "キル", "サーバー", "プレミアム"}
        local tabButtons = {}

        for i, tabName in ipairs(tabs) do
            local btn = Instance.new("TextButton")
            btn.Size = UDim2.new(1/6, -2, 1, 0)
            btn.Position = UDim2.new((i-1)/6, 1, 0, 0)
            btn.BackgroundColor3 = i == 1 and Color3.fromRGB(255, 120, 50) or Color3.fromRGB(30, 30, 50)
            btn.BackgroundTransparency = i == 1 and 0.2 or 0.4
            btn.Text = tabName
            btn.TextColor3 = Color3.fromRGB(255, 255, 255)
            btn.TextSize = 11
            btn.Font = Enum.Font.GothamBold
            btn.Parent = tabFrame
            
            local btnCorner = Instance.new("UICorner")
            btnCorner.CornerRadius = UDim.new(0, 4)
            btnCorner.Parent = btn

            btn.MouseButton1Click:Connect(function()
                currentTab = tabName
                for _, b in ipairs(tabButtons) do
                    b.BackgroundColor3 = Color3.fromRGB(30, 30, 50)
                    b.BackgroundTransparency = 0.4
                end
                btn.BackgroundColor3 = Color3.fromRGB(255, 120, 50)
                btn.BackgroundTransparency = 0.2
                updateContent(tabName)
            end)
            table.insert(tabButtons, btn)
        end

        -- ===== コンテンツ =====
        local contentFrame = Instance.new("ScrollingFrame")
        contentFrame.Size = UDim2.new(0.6, -10, 1, -95)
        contentFrame.Position = UDim2.new(0, 5, 0, 82)
        contentFrame.BackgroundTransparency = 1
        contentFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
        contentFrame.ScrollBarThickness = 3
        contentFrame.Parent = mainFrame

        local actionCategories = {
            ["キック"] = {
                {"Kick Selected", Color3.fromRGB(255, 0, 0), KickSelected},
                {"Kick All", Color3.fromRGB(200, 0, 0), KickAll},
                {"Ragdoll Kill", Color3.fromRGB(150, 0, 0), RagdollKill},
                {"Drift Kick", Color3.fromRGB(0, 150, 200), DriftKick},
                {"Normal Kick", Color3.fromRGB(200, 180, 50), NormalKick},
                {"No Blob Kick", Color3.fromRGB(200, 50, 200), NoBlobKick},
            },
            ["アンチ"] = {
                {"Anti Blob", Color3.fromRGB(100, 0, 150), AntiBlob},
                {"Anti Poison", Color3.fromRGB(0, 150, 50), AntiPoison},
            },
            ["エフェクト"] = {
                {"Dance", Color3.fromRGB(50, 200, 100), Dance},
                {"Feather", Color3.fromRGB(180, 180, 200), Feather},
                {"Fly", Color3.fromRGB(100, 180, 200), Fly},
                {"Particles", Color3.fromRGB(255, 100, 255), ParticleEffect},
            },
            ["キル"] = {
                {"Kill Switch", Color3.fromRGB(200, 50, 50), KillSwitch},
                {"Loop Kill", Color3.fromRGB(200, 150, 50), LoopKill},
                {"Kill", Color3.fromRGB(150, 50, 200), Kill},
                {"All Kill", Color3.fromRGB(100, 50, 200), AllKill},
                {"All Kick", Color3.fromRGB(50, 200, 200), AllKick},
                {"Kill Others", Color3.fromRGB(150, 0, 150), KillOthers},
            },
            ["サーバー"] = {
                {"Server Access", Color3.fromRGB(255, 100, 0), ServerAccess},
                {"Freeze All", Color3.fromRGB(0, 100, 255), FreezeAll},
                {"Crash Server", Color3.fromRGB(255, 0, 100), CrashServer},
            },
            ["プレミアム"] = {
                {"ESP", Color3.fromRGB(0, 255, 255), toggleESP},
                {"Teleport", Color3.fromRGB(0, 200, 255), TeleportToPlayer},
                {"Infinite Jump", Color3.fromRGB(255, 200, 0), InfiniteJump},
                {"Speed Hack", Color3.fromRGB(255, 150, 0), SpeedHack},
                {"Invisible", Color3.fromRGB(200, 200, 255), Invisible},
            },
        }

        local contentButtons = {}

        local function updateContent(tabName)
            for _, btn in ipairs(contentButtons) do
                btn:Destroy()
            end
            contentButtons = {}

            local items = actionCategories[tabName] or {}
            local y = 0
            for _, data in ipairs(items) do
                local btn = Instance.new("TextButton")
                btn.Size = UDim2.new(1, 0, 0, 28)
                btn.Position = UDim2.new(0, 0, 0, y)
                btn.BackgroundColor3 = data[2]
                btn.BackgroundTransparency = 0.25
                btn.Text = data[1]
                btn.TextColor3 = Color3.fromRGB(255, 255, 255)
                btn.TextSize = 12
                btn.TextXAlignment = Enum.TextXAlignment.Left
                btn.Font = Enum.Font.GothamBold
                btn.Parent = contentFrame

                local btnCorner = Instance.new("UICorner")
                btnCorner.CornerRadius = UDim.new(0, 4)
                btnCorner.Parent = btn

                btn.MouseButton1Click:Connect(data[3])
                table.insert(contentButtons, btn)
                y = y + 32
            end
            contentFrame.CanvasSize = UDim2.new(0, 0, 0, y + 10)
        end

        updateContent("キック")

        -- ===== プレイヤーリスト（V2：よりコンパクト） =====
        local playerLabel = Instance.new("TextLabel")
        playerLabel.Size = UDim2.new(0, 120, 0, 18)
        playerLabel.Position = UDim2.new(1, -130, 0, 45)
        playerLabel.BackgroundTransparency = 1
        playerLabel.Text = "プレイヤー"
        playerLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
        playerLabel.TextSize = 11
        playerLabel.TextXAlignment = Enum.TextXAlignment.Left
        playerLabel.Font = Enum.Font.GothamBold
        playerLabel.Parent = mainFrame

        local plist = Instance.new("ScrollingFrame")
        plist.Size = UDim2.new(0, 120, 0, 140)
        plist.Position = UDim2.new(1, -130, 0, 65)
        plist.BackgroundColor3 = Color3.fromRGB(15, 15, 25)
        plist.BackgroundTransparency = 0.5
        plist.CanvasSize = UDim2.new(0, 0, 0, 0)
        plist.ScrollBarThickness = 3
        plist.Parent = mainFrame

        local plistCorner = Instance.new("UICorner")
        plistCorner.CornerRadius = UDim.new(0, 4)
        plistCorner.Parent = plist

        local pbuttons = {}
        local function updatePlayers()
            for _, b in ipairs(pbuttons) do
                b:Destroy()
            end
            pbuttons = {}
            local y = 0

            for _, p in ipairs(Players:GetPlayers()) do
                if p == localPlayer then
                    local selfBtn = Instance.new("TextButton")
                    selfBtn.Size = UDim2.new(1, 0, 0, 18)
                    selfBtn.Position = UDim2.new(0, 0, 0, y)
                    selfBtn.BackgroundColor3 = Color3.fromRGB(50, 200, 50)
                    selfBtn.BackgroundTransparency = 0.2
                    selfBtn.Text = "⭐ " .. p.Name
                    selfBtn.TextColor3 = Color3.fromRGB(100, 255, 100)
                    selfBtn.TextSize = 10
                    selfBtn.TextXAlignment = Enum.TextXAlignment.Left
                    selfBtn.Font = Enum.Font.Gotham
                    selfBtn.Parent = plist
                    local selfCorner = Instance.new("UICorner")
                    selfCorner.CornerRadius = UDim.new(0, 4)
                    selfCorner.Parent = selfBtn
                    table.insert(pbuttons, selfBtn)
                    y = y + 22
                    continue
                end
                local b = Instance.new("TextButton")
                b.Size = UDim2.new(1, 0, 0, 18)
                b.Position = UDim2.new(0, 0, 0, y)
                b.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
                b.BackgroundTransparency = 0.3
                b.Text = "👤 " .. p.Name
                b.TextColor3 = Color3.fromRGB(255, 255, 255)
                b.TextSize = 10
                b.TextXAlignment = Enum.TextXAlignment.Left
                b.Font = Enum.Font.Gotham
                b.Parent = plist
                local bCorner = Instance.new("UICorner")
                bCorner.CornerRadius = UDim.new(0, 4)
                bCorner.Parent = b

                b.MouseButton1Click:Connect(function()
                    for _, btn in ipairs(pbuttons) do
                        btn.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
                        btn.BackgroundTransparency = 0.3
                    end
                    b.BackgroundColor3 = Color3.fromRGB(255, 120, 50)
                    b.BackgroundTransparency = 0.2
                    SelectPlayer(p)
                end)
                table.insert(pbuttons, b)
                y = y + 22
            end
            plist.CanvasSize = UDim2.new(0, 0, 0, y + 10)
        end
        updatePlayers()

        local refreshBtn = Instance.new("TextButton")
        refreshBtn.Size = UDim2.new(0, 120, 0, 20)
        refreshBtn.Position = UDim2.new(1, -130, 0, 210)
        refreshBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 75)
        refreshBtn.BackgroundTransparency = 0.3
        refreshBtn.Text = "🔄 更新"
        refreshBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        refreshBtn.TextSize = 10
        refreshBtn.Font = Enum.Font.Gotham
        refreshBtn.Parent = mainFrame

        local refreshCorner = Instance.new("UICorner")
        refreshCorner.CornerRadius = UDim.new(0, 4)
        refreshCorner.Parent = refreshBtn

        refreshBtn.MouseButton1Click:Connect(function()
            updatePlayers()
            print("プレイヤーリスト更新")
        end)

        -- V2新機能：フッター
        local footer = Instance.new("TextLabel")
        footer.Size = UDim2.new(1, -10, 0, 18)
        footer.Position = UDim2.new(0, 5, 1, -22)
        footer.BackgroundTransparency = 1
        footer.Text = "Suika Hub V2 | Ctrl + 右Ctrlで開閉"
        footer.TextColor3 = Color3.fromRGB(100, 100, 100)
        footer.TextSize = 10
        footer.TextXAlignment = Enum.TextXAlignment.Center
        footer.Font = Enum.Font.Gotham
        footer.Parent = mainFrame
    end

    -- =====================================================
    -- 起動
    -- =====================================================
    createUI()

    print("Suika Hub V2 Loaded!")
    print("V2新機能: リングエフェクト・フッター・強化UI")
    print("開くボタンで開閉 | Ctrl+右Ctrlでも開閉")
    print("K=選択キック L=全員キック Q=通常 E=ドリフト T=ノーブロブ")
    print("X=キルスイッチ Z=オールキル V=オールキック C=サーバーアクセス")
    print("G=ループキル H=キル F=ダンス Y=羽 U=飛行")
    print("B=アンチブロブ P=アンチ毒")
    print("Premium: [=ESP ]=ワープ J=無限ジャンプ S=スピード I=透明")
    print("N=自分以外キル M=パーティクル O=サーバークラッシュ")
end

SuikaHubV2()
```