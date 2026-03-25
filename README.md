repeat task.wait() until game:IsLoaded() and game.Players.LocalPlayer:GetAttribute("LOADED")

local MyPlayer = game.Players.LocalPlayer
local MyChar = MyPlayer.Character or MyPlayer.CharacterAdded:Wait()
local MyHRP = MyChar:WaitForChild("HumanoidRootPart")
local Animations = game.ReplicatedStorage.RSPackageFolder:WaitForChild("Animations")
local MyHumanoid = MyChar:WaitForChild("Humanoid")
local TeleportService = game:GetService('TeleportService')
local httpService = game:GetService('HttpService')
local StatsService = game:GetService("Stats") -- Added for Ping
local BumpAnim = MyHumanoid.Animator:LoadAnimation(Animations:WaitForChild("Bump"))
local BumpPower = 90
local DiveRemote = game.ReplicatedStorage.RSPackageFolder.Mechanics:WaitForChild("Dive")
local DiveAnim = MyHumanoid.Animator:LoadAnimation(Animations:WaitForChild("Dive"))
local LeftDiveAnim = MyHumanoid.Animator:LoadAnimation(Animations:WaitForChild("DiveLeft"))
local RightDiveAnim = MyHumanoid.Animator:LoadAnimation(Animations:WaitForChild("DiveRight"))
local BackDiveAnim = MyHumanoid.Animator:LoadAnimation(Animations:WaitForChild("DiveBack"))
local BackLeftDiveAnim = MyHumanoid.Animator:LoadAnimation(Animations:WaitForChild("DiveBackLeft"))
local BackRightDiveAnim = MyHumanoid.Animator:LoadAnimation(Animations:WaitForChild("DiveBackRight"))
local FrontLeftDiveAnim = MyHumanoid.Animator:LoadAnimation(Animations:WaitForChild("DiveFrontLeft"))
local FrontRightDiveAnim = MyHumanoid.Animator:LoadAnimation(Animations:WaitForChild("DiveFrontRight"))
queueteleport = (syn and syn.queue_on_teleport) or queue_on_teleport or (fluxus and fluxus.queue_on_teleport)
local ClosestNet
local ClosestNetDistance = math.huge
local ClosestAntenna
local ClosestAntennaDistance = math.huge
local CurrentCamera = workspace.CurrentCamera
local Direction
local Http = game:GetService("HttpService")

DiveAnim.Priority = Enum.AnimationPriority.Action2
LeftDiveAnim.Priority = Enum.AnimationPriority.Action2
RightDiveAnim.Priority = Enum.AnimationPriority.Action2
BackDiveAnim.Priority = Enum.AnimationPriority.Action2
FrontLeftDiveAnim.Priority = Enum.AnimationPriority.Action2
FrontRightDiveAnim.Priority = Enum.AnimationPriority.Action2
BackLeftDiveAnim.Priority = Enum.AnimationPriority.Action2
BackRightDiveAnim.Priority = Enum.AnimationPriority.Action2
BumpAnim.Priority = Enum.AnimationPriority.Action2

local CAS = game:GetService("ContextActionService")

local WeaponList = {
    [1] = 'HYBRID SERVE',
	[2] = 'IRON WALL',
	[3] = 'SAFEGUARD',
	[4] = 'QUICK STEP',
	[5] = 'EASY RECEIVE',
	[6] = 'ANALYTIC',
	[7] = 'SWIFT RECOVERY',
	[8] = 'CONDUCTOR',
	[9] = 'POWERFUL',
	[10] = 'FLOAT',
	[11] = 'PERFECT TOSS',
	[12] = 'ALTRUIST',
	[13] = 'SECOND WIND',
	[14] = 'SOFT TOUCH',
	[15] = 'GUARDIAN',
	[16] = 'SYNCHRO',
    [17] = 'SWAY',
	[18] = 'PROUD SAVE',
    [19] = 'CLUTCH',
    [20] = 'DIVER',
    [21] = 'RALLY',
    [22] = 'GAMER',
    [23] = 'FLEXIBLE',
    [24] = 'TAROT',
    [25] = 'FLASH',
    [26] = 'RECEIVE BREAK',
    [27] = 'VORTEX',
    [28] = 'PRECISION',
    [29] = 'QUICK REFLEX',
    [30] = 'OWL',
    [31] = 'STOP SET',
    [32] = 'DOMINATION'
}
local HeightList = {
    [1] = "5'0",
    [2] = "5'1",
    [3] = "5'2",
    [4] = "5'3",
    [5] = "5'4",
    [6] = "5'5",
    [7] = "5'6",
    [8] = "5'7",
    [9] = "5'8",
    [10] = "5'9",
    [11] = "5'10",
    [12] = "5'11",
    [13] = "6'0",
    [14] = "6'1",
    [15] = "6'2",
    [16] = "6'3",
    [17] = "6'4",
    [18] = "6'5",
    [19] = "6'6",
    [20] = "6'7",
    [21] = "6'8",
    [22] = "6'9",
    [23] = "6'10",
    [24] = "6'11",
    [25] = "7'0"
}
local FlowTypeList = {
    [1] = 'COOLDOWN',
    [2] = 'RECHITBOX',
    [3] = 'AERIALHITBOX',
    [4] = 'JUMPHEIGHT',
    [5] = 'POWER',
    [6] = 'SPRINTSPEED',
    [7] = 'PERFECTSETTING',
}
local FirstWeapons = {}
local SecondWeapons = {}
local SelectedHeights = {}
local SelectedFlowTypes = {}
local AutoSpin = false
local SetTypeList = {
    [1] = 'Antenna',
    [2] = 'Player'
}
getgenv().SelectedFlowPercentage = 20
--local Yen = MyPlayer.Backpack:WaitForChild("Yen").Value
getgenv().EnableAutoDive = false

--// UI Setup
local repo = 'https://raw.githubusercontent.com/violin-suzutsuki/LinoriaLib/main/'
local Library = loadstring(game:HttpGet(repo .. 'Library.lua'))()
local ThemeManager = loadstring(game:HttpGet(repo .. 'addons/ThemeManager.lua'))()
local SaveManager = loadstring(game:HttpGet(repo .. 'addons/SaveManager.lua'))()
local Window = Library:CreateWindow({
    Title = 'Vevo Hub (Spiked) :fire:',
    Center = true,
    AutoShow = true,
    TabPadding = 8,
    MenuFadeTime = 0.2
})
local Tabs = {
    Game = Window:AddTab('Game'),
    Player = Window:AddTab('Player'),
    Autospin = Window:AddTab('Autospin'),
    ['UI Settings'] = Window:AddTab('UI Settings'),
    Credits = Window:AddTab('Credits')
}
local Sections = {
    Spike = Tabs.Game:AddLeftGroupbox('Spiking'),
    Rec = Tabs.Game:AddLeftGroupbox('Receiving'),
    Set = Tabs.Game:AddRightGroupbox('Sets'),
	Flow = Tabs.Game:AddLeftGroupbox('Flow'),
	Player = Tabs.Player:AddLeftGroupbox('Player'),
    Menu = Tabs['UI Settings']:AddLeftGroupbox('Menu'),
    Servers = Tabs['UI Settings']:AddLeftGroupbox('Servers'),
    FirstWeapon = Tabs.Autospin:AddLeftGroupbox('FirstWeapon'),
    SecondWeapon = Tabs.Autospin:AddRightGroupbox('SecondWeapon'),
    HeightTab = Tabs.Autospin:AddLeftGroupbox('Height'),
    FlowTab = Tabs.Autospin:AddRightGroupbox('Flow'),
    Info = Tabs.Autospin:AddLeftGroupbox('Spin'),
}

local ThemeManager = {} do
	ThemeManager.Folder = 'LinoriaLibSettings'
	-- if not isfolder(ThemeManager.Folder) then makefolder(ThemeManager.Folder) end

	ThemeManager.Library = nil
    ThemeManager.BuiltInThemes = {
        ['Lunar'] = {
            1,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"0f1a23","AccentColor":"ffc62e","BackgroundColor":"0c1720","OutlineColor":"20303e"}')
        },
        ['Neverlose'] = {
            2,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"000f1e","AccentColor":"00b4f0","BackgroundColor":"050514","OutlineColor":"0a1e28"}')
        },
        ['Oceanic'] = {
            4,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"2c2a4a","AccentColor":"0099cc","BackgroundColor":"20203b","OutlineColor":"3a385e"}')
        },
        ['Cool Breeze'] = {
            5,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"3a3f44","AccentColor":"1eb980","BackgroundColor":"2c3034","OutlineColor":"465358"}')
        },
        ['Vibrant Neon'] = {
            6,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"333333","AccentColor":"ff69b4","BackgroundColor":"1a1a1a","OutlineColor":"2c2c2c"}')
        },
        ['Electric Sky'] = {
            7,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"1f2430","AccentColor":"66ccff","BackgroundColor":"141a25","OutlineColor":"292f3f"}')
        },
        ['Pastel Prism'] = {
            8,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"303030","AccentColor":"ffcc00","BackgroundColor":"1f1f1f","OutlineColor":"343434"}')
        },
        ['Frosty Mint'] = {
            9,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"384c58","AccentColor":"00ffcc","BackgroundColor":"293940","OutlineColor":"394e5d"}')
        },
        ['Rainbow Haze'] = {
            10,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"444c56","AccentColor":"ffaa00","BackgroundColor":"343a44","OutlineColor":"4e545e"}')
        },
        ['Mystic Galaxy'] = {
            11,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"2e2d3a","AccentColor":"b366ff","BackgroundColor":"1f1e28","OutlineColor":"383f4d"}')
        },
        ['Crimson Sunrise'] = {
            12,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"5d0f0f","AccentColor":"ff5454","BackgroundColor":"3e0a0a","OutlineColor":"5c2c2c"}')
        },
        ['Enchanted Forest'] = {
            13,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"2a3b30","AccentColor":"00ffaa","BackgroundColor":"1d2923","OutlineColor":"394c5b"}')
        },
        ['Dark Citrus'] = {
            14,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"363636","AccentColor":"ffa500","BackgroundColor":"262626","OutlineColor":"3f3f3f"}')
        },
        ['Moonlit Lavender'] = {
            15,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"302b3f","AccentColor":"cc99ff","BackgroundColor":"221f2f","OutlineColor":"3c3a4e"}')
        },
        ['Azure Dreams'] = {
            16,
            httpService:JSONDecode('{"FontColor":"ffffff","MainColor":"252c33","AccentColor":"00ffff","BackgroundColor":"181f25","OutlineColor":"313b42"}')
        },
    }

	function ThemeManager:ApplyTheme(theme)
		local customThemeData = self:GetCustomTheme(theme)
		local data = customThemeData or self.BuiltInThemes[theme]

		if not data then return end

		-- custom themes are just regular dictionaries instead of an array with { index, dictionary }

		local scheme = data[2]
		for idx, col in next, customThemeData or scheme do
			self.Library[idx] = Color3.fromHex(col)
			
			if Options[idx] then
				Options[idx]:SetValueRGB(Color3.fromHex(col))
			end
		end

		self:ThemeUpdate()
	end

	function ThemeManager:ThemeUpdate()
		-- This allows us to force apply themes without loading the themes tab :)
		local options = { "FontColor", "MainColor", "AccentColor", "BackgroundColor", "OutlineColor" }
		for i, field in next, options do
			if Options and Options[field] then
				self.Library[field] = Options[field].Value
			end
		end

		self.Library.AccentColorDark = self.Library:GetDarkerColor(self.Library.AccentColor);
		self.Library:UpdateColorsUsingRegistry()
	end

	function ThemeManager:LoadDefault()		
		local theme = 'Default'
		local content = isfile(self.Folder .. '/themes/default.txt') and readfile(self.Folder .. '/themes/default.txt')

		local isDefault = true
		if content then
			if self.BuiltInThemes[content] then
				theme = content
			elseif self:GetCustomTheme(content) then
				theme = content
				isDefault = false;
			end
		elseif self.BuiltInThemes[self.DefaultTheme] then
		 	theme = self.DefaultTheme
		end

		if isDefault then
			Options.ThemeManager_ThemeList:SetValue(theme)
		else
			self:ApplyTheme(theme)
		end
	end

	function ThemeManager:SaveDefault(theme)
		writefile(self.Folder .. '/themes/default.txt', theme)
	end

	function ThemeManager:CreateThemeManager(groupbox)
		groupbox:AddLabel('Background color'):AddColorPicker('BackgroundColor', { Default = self.Library.BackgroundColor });
		groupbox:AddLabel('Main color')	:AddColorPicker('MainColor', { Default = self.Library.MainColor });
		groupbox:AddLabel('Accent color'):AddColorPicker('AccentColor', { Default = self.Library.AccentColor });
		groupbox:AddLabel('Outline color'):AddColorPicker('OutlineColor', { Default = self.Library.OutlineColor });
		groupbox:AddLabel('Font color')	:AddColorPicker('FontColor', { Default = self.Library.FontColor });

		local ThemesArray = {}
		for Name, Theme in next, self.BuiltInThemes do
			table.insert(ThemesArray, Name)
		end

		table.sort(ThemesArray, function(a, b) return self.BuiltInThemes[a][1] < self.BuiltInThemes[b][1] end)

		groupbox:AddDivider()
		groupbox:AddDropdown('ThemeManager_ThemeList', { Text = 'Theme list', Values = ThemesArray, Default = 1 })

		groupbox:AddButton('Set as default', function()
			self:SaveDefault(Options.ThemeManager_ThemeList.Value)
			self.Library:Notify(string.format('Set default theme to %q', Options.ThemeManager_ThemeList.Value))
		end)

		Options.ThemeManager_ThemeList:OnChanged(function()
			self:ApplyTheme(Options.ThemeManager_ThemeList.Value)
		end)

		groupbox:AddDivider()
		groupbox:AddInput('ThemeManager_CustomThemeName', { Text = 'Custom theme name' })
		groupbox:AddDropdown('ThemeManager_CustomThemeList', { Text = 'Custom themes', Values = self:ReloadCustomThemes(), AllowNull = true, Default = 1 })
		groupbox:AddDivider()
		
		groupbox:AddButton('Save theme', function() 
			self:SaveCustomTheme(Options.ThemeManager_CustomThemeName.Value)

			Options.ThemeManager_CustomThemeList:SetValues(self:ReloadCustomThemes())
			Options.ThemeManager_CustomThemeList:SetValue(nil)
		end):AddButton('Load theme', function() 
			self:ApplyTheme(Options.ThemeManager_CustomThemeList.Value) 
		end)

		groupbox:AddButton('Refresh list', function()
			Options.ThemeManager_CustomThemeList:SetValues(self:ReloadCustomThemes())
			Options.ThemeManager_CustomThemeList:SetValue(nil)
		end)

		groupbox:AddButton('Set as default', function()
			if Options.ThemeManager_CustomThemeList.Value ~= nil and Options.ThemeManager_CustomThemeList.Value ~= '' then
				self:SaveDefault(Options.ThemeManager_CustomThemeList.Value)
				self.Library:Notify(string.format('Set default theme to %q', Options.ThemeManager_CustomThemeList.Value))
			end
		end)

		ThemeManager:LoadDefault()

		local function UpdateTheme()
			self:ThemeUpdate()
		end

		Options.BackgroundColor:OnChanged(UpdateTheme)
		Options.MainColor:OnChanged(UpdateTheme)
		Options.AccentColor:OnChanged(UpdateTheme)
		Options.OutlineColor:OnChanged(UpdateTheme)
		Options.FontColor:OnChanged(UpdateTheme)
	end

	function ThemeManager:GetCustomTheme(file)
		local path = self.Folder .. '/themes/' .. file
		if not isfile(path) then
			return nil
		end

		local data = readfile(path)
		local success, decoded = pcall(httpService.JSONDecode, httpService, data)
		
		if not success then
			return nil
		end

		return decoded
	end

	function ThemeManager:SaveCustomTheme(file)
		if file:gsub(' ', '') == '' then
			return self.Library:Notify('Invalid file name for theme (empty)', 3)
		end

		local theme = {}
		local fields = { "FontColor", "MainColor", "AccentColor", "BackgroundColor", "OutlineColor" }

		for _, field in next, fields do
			theme[field] = Options[field].Value:ToHex()
		end

		writefile(self.Folder .. '/themes/' .. file .. '.json', httpService:JSONEncode(theme))
	end

	function ThemeManager:ReloadCustomThemes()
		local list = listfiles(self.Folder .. '/themes')

		local out = {}
		for i = 1, #list do
			local file = list[i]
			if file:sub(-5) == '.json' then
				-- i hate this but it has to be done ...

				local pos = file:find('.json', 1, true)
				local char = file:sub(pos, pos)

				while char ~= '/' and char ~= '\\' and char ~= '' do
					pos = pos - 1
					char = file:sub(pos, pos)
				end

				if char == '/' or char == '\\' then
					table.insert(out, file:sub(pos + 1))
				end
			end
		end

		return out
	end

	function ThemeManager:SetLibrary(lib)
		self.Library = lib
	end

	function ThemeManager:BuildFolderTree()
		local paths = {}

		-- build the entire tree if a path is like some-hub/phantom-forces
		-- makefolder builds the entire tree on Synapse X but not other exploits

		local parts = self.Folder:split('/')
		for idx = 1, #parts do
			paths[#paths + 1] = table.concat(parts, '/', 1, idx)
		end

		table.insert(paths, self.Folder .. '/themes')
		table.insert(paths, self.Folder .. '/settings')

		for i = 1, #paths do
			local str = paths[i]
			if not isfolder(str) then
				makefolder(str)
			end
		end
	end

	function ThemeManager:SetFolder(folder)
		self.Folder = folder
		self:BuildFolderTree()
	end

	function ThemeManager:CreateGroupBox(tab)
		assert(self.Library, 'Must set ThemeManager.Library first!')
		return tab:AddLeftGroupbox('Themes')
	end

	function ThemeManager:ApplyToTab(tab)
		assert(self.Library, 'Must set ThemeManager.Library first!')
		local groupbox = self:CreateGroupBox(tab)
		self:CreateThemeManager(groupbox)
	end

	function ThemeManager:ApplyToGroupbox(groupbox)
		assert(self.Library, 'Must set ThemeManager.Library first!')
		self:CreateThemeManager(groupbox)
	end

	ThemeManager:BuildFolderTree()
end


--// HELPER FUNCTIONS
local function playAnimation(id)
	local anim = Instance.new("Animation")
	anim.AnimationId = "rbxassetid://" .. id
	return MyHumanoid.Animator:LoadAnimation(anim)
end

local function GetPing()
    -- Returns ping in seconds (e.g., 0.1 for 100ms)
    return StatsService.Network.ServerStatsItem["Data Ping"]:GetValue() / 1000
end

if not workspace:FindFirstChild('Predictions') then
    local PredictionsFolder = Instance.new('Folder')
    PredictionsFolder.Parent = workspace
    PredictionsFolder.Name = 'Predictions'
end

local Predictions = {}

local function isLandingInCourt(pos)
    -- Raycast down from above the predicted spot to check if it hits a court part
    local rayOrigin = pos + Vector3.new(0, 10, 0)
    local rayDirection = Vector3.new(0, -20, 0)
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Include
    
    local hitboxContainers = {}
    if workspace:FindFirstChild("InHitbox") then table.insert(hitboxContainers, workspace.InHitbox) end
    if workspace:FindFirstChild("FunctionalityHitboxes") then
        for _, child in ipairs(workspace.FunctionalityHitboxes:GetChildren()) do
            if child.Name == "InHitbox" then table.insert(hitboxContainers, child) end
        end
    end
    raycastParams.FilterDescendantsInstances = hitboxContainers

    local rayResult = workspace:Raycast(rayOrigin, rayDirection, raycastParams)
    return rayResult ~= nil
end

local function formula(a, b, c)
    local discriminant = (b*b) - 4 * a * c
    if discriminant < 0 then return 0 end
    local x1 = (-b + math.sqrt(discriminant)) / (2 * a)
    local x2 = (-b - math.sqrt(discriminant)) / (2 * a)
    if x2 > x1 and x2 > 0 then return x2 elseif x1 > 0 then return x1 else return 0 end
end

local function findLandingPosition(velocityVector, startingPosition)
    local acc = -workspace.Gravity
    -- Solve for time when Y hits 0 (floor)
    local seconds = formula((0.5 * acc), velocityVector.Y, startingPosition.Y)
    
    if seconds <= 0 then 
        return startingPosition 
    end
    
    local horizontalVel = Vector3.new(velocityVector.X, 0, velocityVector.Z)
    local endingOffset = horizontalVel * seconds
    
    -- We assume the floor is at Y = 0. Adjust if the court is higher/lower.
    local finalPos = Vector3.new(startingPosition.X, 0, startingPosition.Z) + endingOffset
    
    return finalPos
end

local function createPartAtLandZone(pos)
    -- DEBUG: Print if position is weird
    if pos.Y > 1 then 
        -- warn("Prediction high in air: ", pos) 
    end

    local Predictionpart = Instance.new("Part")
    Predictionpart.Size = Vector3.new(1.5, 1.5, 1.5) -- Slightly larger to see
    Predictionpart.Shape = Enum.PartType.Ball
    Predictionpart.BrickColor = BrickColor.new("Really red") -- Red for visibility
    Predictionpart.Material = Enum.Material.Neon
    Predictionpart.Transparency = 0.3 -- Visible immediately
    Predictionpart.CanCollide = false
    Predictionpart.Anchored = true
    Predictionpart.CFrame = CFrame.new(pos)
    Predictionpart.Parent = workspace.Predictions

    task.delay(0.1, function()
        -- Logic to keep/destroy based on distance
        local dist = (MyHRP.Position - pos).Magnitude
        
        -- Relaxed check: removed IsLandingInCourt for visual debugging so you can see parts even if court check fails
        if dist < 60 then 
            Predictions = {Predictionpart}
            Predictionpart.BrickColor = BrickColor.new("Really black") -- Turn black if valid and close
        else
            Predictionpart:Destroy()
            return
        end
        
        -- Fade out logic
        task.wait(0.5)
        if Predictionpart and Predictionpart.Parent then Predictionpart.Transparency = 0.5 end
        task.wait(0.5)
        if Predictionpart and Predictionpart.Parent then Predictionpart.Transparency = 0.8 end
        task.wait(0.5)
        if Predictionpart and Predictionpart.Parent then Predictionpart:Destroy() end
    end)
end

local function createTransparentPartAtLandZone(pos: Vector3)
    -- DEBUG: Print if position is weird
    if pos.Y > 1 then 
        -- warn("Prediction high in air: ", pos) 
    end

    local Predictionpart = Instance.new("Part")
    Predictionpart.Size = Vector3.new(1.5, 1.5, 1.5) -- Slightly larger to see
    Predictionpart.Shape = Enum.PartType.Ball
    Predictionpart.BrickColor = BrickColor.new("Really red") -- Red for visibility
    Predictionpart.Material = Enum.Material.Neon
    Predictionpart.Transparency = 1 -- Visible immediately
    Predictionpart.CanCollide = false
    Predictionpart.Anchored = true
    Predictionpart.CFrame = CFrame.new(pos)
    Predictionpart.Parent = workspace.Predictions

    task.delay(0.1, function()
        -- Logic to keep/destroy based on distance
        local dist = (MyHRP.Position - pos).Magnitude
        
        -- Relaxed check: removed IsLandingInCourt for visual debugging so you can see parts even if court check fails
        if dist < 60 then 
            Predictions = {Predictionpart}
            Predictionpart.BrickColor = BrickColor.new("Really black") -- Turn black if valid and close
        else
            Predictionpart:Destroy()
            return
        end
        
        -- Fade out logic
        task.wait(0.5)
        if Predictionpart and Predictionpart.Parent then Predictionpart:Destroy() end
    end)
end

-- // FIXED DIRECTION LOGIC (Uses Character Relative Space)
function DiveDirection(targetPos)
    -- Calculate position relative to where the character is facing
    local localPos = MyHRP.CFrame:PointToObjectSpace(targetPos)
    local angle = math.deg(math.atan2(localPos.X, -localPos.Z)) 
    
    -- Mapping 8 directions based on the angle
    if angle >= -22.5 and angle <= 22.5 then return "FrontDive"
    elseif angle > 22.5 and angle <= 67.5 then return "FrontRightDive"
    elseif angle > 67.5 and angle <= 112.5 then return "RightDive"
    elseif angle > 112.5 and angle <= 157.5 then return "BackRightDive"
    elseif angle > 157.5 or angle <= -157.5 then return "BackDive"
    elseif angle > -157.5 and angle <= -112.5 then return "BackLeftDive"
    elseif angle > -112.5 and angle <= -67.5 then return "LeftDive"
    elseif angle > -67.5 and angle < -22.5 then return "FrontLeftDive"
    end
    return "FrontDive"
end

local isDiving = false
local LastDiveTime = 0
local DiveCooldown = 2.5

local function adjust_vector3(vec, target_sum)
    local x, y, z = vec.X, 0, vec.Z

    local current_sum = math.abs(x) + math.abs(z)
    if current_sum == 0 then
        return Vector3.new(target_sum / 2, 0, target_sum / 2)
    end

    local scaleFactor = target_sum / current_sum
    local new_x = x * scaleFactor
    local new_z = z * scaleFactor

    return Vector3.new(new_x, 0, new_z)
end

-- // FIXED DIVE FUNCTION (Higher Speed + Correct Anims)
function Dive(predPos)
    if isDiving or (tick() - LastDiveTime < DiveCooldown) then return end
    
    isDiving = true
    LastDiveTime = tick()

    local diveDir = DiveDirection(predPos)
    
    local v121 = Instance.new("Attachment", MyHRP)
    local DiveMovement = Instance.new("LinearVelocity", MyHRP)
    DiveMovement.Attachment0 = v121
    DiveMovement.ForceLimitMode = Enum.ForceLimitMode.PerAxis
    DiveMovement.MaxAxesForce = Vector3.new(1, 0, 1) * 25000 -- Increased force limit
    
    local PredictionDiveDirection = (predPos - MyHRP.Position).Unit
    -- Initial Power boosted to 650 for that "fast" start
    local PredictionDiveDirection = MyHRP.Position - predPos
    local raw_velocity = Vector3.new(-PredictionDiveDirection.X * 3.5, 0, -PredictionDiveDirection.Z * 3.5)
    local adjusted_velocity = adjust_vector3(raw_velocity, 570)
    DiveMovement.VectorVelocity = adjusted_velocity
    
    local RemoteDir = "FrontDive"
    
    -- Stop any playing dive animations first to prevent overlapping
    local allAnims = {DiveAnim, LeftDiveAnim, RightDiveAnim, BackDiveAnim, FrontLeftDiveAnim, FrontRightDiveAnim, BackLeftDiveAnim, BackRightDiveAnim}
    for _, a in pairs(allAnims) do a:Stop() end

    -- Play the correct animation based on the new logic
    if diveDir == "FrontDive" then DiveAnim:Play()
    elseif diveDir == "FrontRightDive" then FrontRightDiveAnim:Play()
    elseif diveDir == "FrontLeftDive" then FrontLeftDiveAnim:Play()
    elseif diveDir == "RightDive" then RightDiveAnim:Play(); RemoteDir = "RightDive"
    elseif diveDir == "LeftDive" then LeftDiveAnim:Play(); RemoteDir = "LeftDive"
    elseif diveDir == "BackDive" then BackDiveAnim:Play(); RemoteDir = "BackDive"
    elseif diveDir == "BackRightDive" then BackRightDiveAnim:Play(); RemoteDir = "BackDive"
    elseif diveDir == "BackLeftDive" then BackLeftDiveAnim:Play(); RemoteDir = "BackDive"
    end
    
    DiveRemote:FireServer(RemoteDir)
    
    -- FRICTION: This creates the "Slowly come to a stop" effect
    local DecayConnection
    DecayConnection = game:GetService("RunService").RenderStepped:Connect(function(dt)
        if DiveMovement and DiveMovement.Parent then
            local v = DiveMovement.VectorVelocity
            -- 0.1 friction is smoother than 0.15, letting you slide further
            DiveMovement.VectorVelocity = v - v * (0.15 * (60 / (1 / dt)))
        end
    end)
    
    -- Cleanup: 1.2 seconds allows for a longer, more realistic slide
    task.delay(1, function()
        if DecayConnection then DecayConnection:Disconnect() end
        if v121 then v121:Destroy() end
        if DiveMovement then DiveMovement:Destroy() end
        isDiving = false
    end)
end

task.spawn(function()
    local DIVE_KEY = Enum.KeyCode.V

    CAS:BindActionAtPriority("BlockManualInput", function(actionName, inputState, inputObject)
    if isDiving then
        return Enum.ContextActionResult.Sink 
    end

    return Enum.ContextActionResult.Pass
end, false, 2000, DIVE_KEY)
end
)

-- // UPDATED AUTO-RECEIVE LOOP
-- Replace the relevant section in your main loop with this:


--[[    local v129 = game:GetService("RunService").RenderStepped:Connect(function(p127)
			local v128 = DiveMovement.VectorVelocity
			DiveMovement.VectorVelocity = v128 - v128 * (0.15 * (60 / (1 / p127)))
		end)
    task.wait(1)
    v121:Destroy()
    DiveMovement:Destroy()
    task.wait(0.1)
    DiveAnim:Stop()
    v129:Disconnect()]]

-- // NEW BUMP FUNCTION WITH AUTO AIM
function Bump()
    -- Auto-Aim Logic: Aim towards center of net
    local NetPosition = Vector3.new(0, 15, 0)
    local AimDirection = (NetPosition - MyHRP.Position).Unit
    -- Add a slight upward curve
    local PassTarget = (AimDirection + Vector3.new(0, 0.5, 0)).Unit

    local MouseX = MyPlayer:GetMouse().Hit.LookVector.X
    local MyHRPLookY = -MyPlayer.Character.HumanoidRootPart.CFrame.LookVector.Y
    local MouseZ = MyPlayer:GetMouse().Hit.LookVector.Z

    if not BumpAnim.IsPlaying then
        BumpAnim:Play()
        BumpAnim:AdjustSpeed(1.5)
        -- Fire with auto-aim direction instead of mouse
        game:GetService("ReplicatedStorage").RSPackageFolder.Mechanics.Pass:FireServer(Vector3.new(MouseX, MyHRPLookY, MouseZ) - Vector3.new(0, 0.5, 0), BumpPower)
    else
        task.wait(0.4)
    end
end

function ProperHeight(Number)
    for _,Rarity in pairs(game.ReplicatedStorage.RSPackageFolder.Heights:GetChildren()) do
        for _,Heights in pairs(Rarity:GetChildren()) do
            if Heights.Name == Number then
                return Heights.TextLabel.Text
            end
        end
    end
end

-- // AUTO RECEIVE LOGIC WITH PING COMP, DYNAMIC REACH & DIRECTION FILTERING
local LastRecieveTime = 0
local RecieveDebounce = 0.3

Sections.Rec:AddLabel('Enable Auto Receive'):AddKeyPicker('AutoRecKeyBind', {
    Default = 'Y',
    Mode = 'Toggle',
	Text = 'Auto Receive',
    NoUI = false,
    Callback = function(Value)
        getgenv().AutoRec = Value
        while getgenv().AutoRec do
            task.wait() 
            local currentTime = tick()
            if currentTime - LastRecieveTime < RecieveDebounce then continue end

            if not workspace:FindFirstChild("BallFolderServer") then continue end

            for i, v in pairs(workspace.BallFolderServer:GetChildren()) do
                local Ball = v:FindFirstChild('Ball')
                local VelocityObj = v:FindFirstChild('Velocity')
                local Shadow = v:FindFirstChild('Shadow')
                
                if not Ball or not Shadow then continue end
                
                local VelocityVector = VelocityObj and VelocityObj.Value or Ball.AssemblyLinearVelocity
                if VelocityVector.Magnitude < 1 then continue end 

                -- 1. Predictions & Calculations
                local Ping = GetPing()
                local PredictedBallPos = Ball.Position + (VelocityVector * Ping)
                local MyPos = MyHRP.Position
                
                local BallMagnitude = (PredictedBallPos - MyPos).Magnitude
                local BallAirDistance = PredictedBallPos.Y - MyPos.Y
                
                local predictedLandPos = findLandingPosition(VelocityVector, Ball.Position)
                local distToPrediction = (MyPos - predictedLandPos).Magnitude
                local ShadowDist = (MyPos - Shadow.Position).Magnitude

                local BallVelocityMag = VelocityVector.Magnitude
                local isHighVelocity = BallVelocityMag > 55 -- Threshold for Spikes vs Sets
                local isBallCurrentOnMySide = math.sign(MyPos.Z) == math.sign(Ball.Position.Z)
                local isOnSameSide = math.sign(MyPos.Z) == math.sign(predictedLandPos.Z)
                local landInCourt = isLandingInCourt(predictedLandPos)

                -- 3. Refined Detection Ranges
                -- Reduced base range from 14 to 11 to prevent "ghost bumps" that miss
                local ReachBuff = math.clamp(VelocityVector.Magnitude / 15, 0, 8) 
                local bumpRange = BallMagnitude <= (12 + ReachBuff) and BallAirDistance <= 10 and BallAirDistance >= -5 and distToPrediction < 20
                
                -- Dive only if: On your side, In court, and far enough away
                local diveRange = false
                if isHighVelocity then
                    -- SPIKE: Dive immediately if it's coming to our side
                    diveRange = isOnSameSide and landInCourt and distToPrediction > 7 and distToPrediction < 75 and BallAirDistance < 45
                else
                    -- SET/SLOW BALL: Wait until ball physically crosses net AND is lower to the ground
                    diveRange = isBallCurrentOnMySide and isOnSameSide and landInCourt and distToPrediction > 7 and distToPrediction < 40 and BallAirDistance < 18
                end                
                -- VISUALIZE PREDICTION
                if getgenv().BallPrediction then
                    createPartAtLandZone(predictedLandPos)
                end

                -- 4. Execution
                if bumpRange then
                    Bump()
                    LastRecieveTime = currentTime
                    break
                end
                if diveRange and getgenv().EnableAutoDive then
                    if tick() - LastDiveTime >= DiveCooldown then
                        Dive(predictedLandPos)
                        LastRecieveTime = currentTime
                        break
                    end
                end
            end
        end
    end
})

Sections.Rec:AddToggle('Enable ball prediction', {
    Text = 'Visual Prediction Only',
    Default = false,
    Tooltip = 'Draws red dots where ball lands',
    Callback = function(Value)
        getgenv().BallPrediction = Value
        -- Logic is now handled inside the main AutoRec loop to prevent double-calculation
        -- If AutoRec is OFF, we run a separate loop for visuals
        if Value and not getgenv().AutoRec then
            task.spawn(function()
                while getgenv().BallPrediction and not getgenv().AutoRec do
                    task.wait()
                    if not workspace:FindFirstChild("BallFolderServer") then continue end
                    for i,v in pairs(workspace.BallFolderServer:GetChildren()) do
                         local Ball = v:FindFirstChild('Ball')
                         local VelocityObj = v:FindFirstChild('Velocity')
                         if Ball then
                            local vel = VelocityObj and VelocityObj.Value or Ball.AssemblyLinearVelocity
                            if vel.Magnitude > 1 then
                                local landPos = findLandingPosition(vel, Ball.Position)
                                createPartAtLandZone(landPos)
                            end
                         end
                    end
                end
            end)
        end
    end
})

Sections.Spike:AddLabel('Strong feint'):AddKeyPicker('SFeintKeyBind', {
    Default = 'X',
    Mode = 'Toggle',
    NoUI = true,
    Callback = function(Value)
        local args = {
            [1] = MyPlayer:GetMouse().Hit.LookVector + Vector3.new(0, 1.5, 0),
            [2] = 90,
            [3] = "FEINT"
        }
        game:GetService("ReplicatedStorage").RSPackageFolder.Mechanics.Spike:FireServer(unpack(args))
    end
})
--[[Sections.Spike:AddSlider('SpikePowerSlider', {
    Text = 'Powerful Spike Power',
    Default = 100,
    Min = 10,
    Max = 5000,
    Rounding = 0,
    Compact = false,
    Callback = function(Boost)
        getgenv().SpikePower = Boost
    end
})
Sections.Spike:AddToggle('SpikeAnimToggle', {
    Text = 'Powerful Spike Animation Toggle',
    Default = false,
    Tooltip = 'Toggles the spike animation for powerful spike',
    Callback = function(Value)
        getgenv().SpikeAnim = Value
	end
})
local SpikeAnim = playAnimation(17652891981)
Sections.Spike:AddLabel('Powerful spike'):AddKeyPicker('SpikeKeyBind', {
    Default = 'J',
    Mode = 'Toggle',
    NoUI = true,
    Callback = function(Value)
        if getgenv().SpikeAnim and not SpikeAnim.IsPlaying then
            SpikeAnim:Play()
        end
        local mouse = MyPlayer:GetMouse().Hit.LookVector
        local args = {
            [1] = Vector3.new(-mouse.X, (-mouse.Y - 0.01), -mouse.Z),
            [2] = -getgenv().SpikePower,
            [3] = "SPIKE"}
        game:GetService("ReplicatedStorage").RSPackageFolder.Mechanics.Spike:FireServer(unpack(args))
    end
})]]
Sections.Player:AddToggle('StamToggle', {
    Text = 'Inf Stam',
    Default = false,
    Tooltip = 'Gives infinite stamina',
    Callback = function(Value)
        if Value then
            MyPlayer.PlayerScripts.Stamina.Value = math.huge
        else
            MyPlayer.PlayerScripts.Stamina.Value = 100
        end
	end
})
Sections.Rec:AddToggle('DiveToggle', {
    Text = 'Dive Toggle',
    Default = false,
    Tooltip = 'Enables diving on auto receive',
    Callback = function(Value)
        getgenv().EnableAutoDive = Value
	end
})
--[[Sections.Rec:AddToggle('TouchToggle', {
    Text = 'Receive after your touch',
    Default = false,
    Tooltip = 'Enables auto receive when its still your touch',
    Callback = function(Value)
        getgenv().EnableTouch = Value
	end
})
Sections.Set:AddDropdown('SetTypesDropdown', {
    Values = SetTypeList,
    Default = 0,
    Multi = false,
    Text = 'Choose where you want the sets to go',
    Tooltip = 'When you set',
    Callback = function(Value)
        getgenv().SetType = Value
        print(getgenv().SetType)
    end
})]]

function UpdateDropdown(DropdownValue, tablee)
    table.clear(tablee)
    for key, isSelected in pairs(DropdownValue) do
        if isSelected then
            table.insert(tablee, key)
        end
    end
end
Sections.FirstWeapon:AddDropdown('FirstWeaponsDropdown', {
    Values = WeaponList,
    Default = {},
    Multi = true,
    Text = 'Weapons',
    Tooltip = 'Choose wanted first weapons',
    Callback = function(Value)
        local FirstWeapons = {}
        UpdateDropdown(Value, FirstWeapons)
    end
})

Sections.SecondWeapon:AddDropdown('SecondWeaponsDropdown', {
    Values = WeaponList,
    Default = {},
    Multi = true,
    Text = 'Weapons',
    Tooltip = 'Choose wanted second weapons',
    Callback = function(Value)
        local SecondWeapons = {}
        UpdateDropdown(Value, SecondWeapons)
    end
})

Sections.HeightTab:AddDropdown('HeightsDropdown', {
    Values = HeightList,
    Default = {},
    Multi = true,
    Text = 'Heights',
    Tooltip = 'Choose wanted Heights',
    Callback = function(Option)
        local SelectedHeights = {}
        UpdateDropdown(Option, SelectedHeights)
    end
})
Sections.FlowTab:AddDropdown('FlowTypeDropdown', {
    Values = FlowTypeList,
    Default = {},
    Multi = true,
    Text = 'Flow Type',
    Tooltip = 'Choose flow type',
    Callback = function(Option)
        UpdateDropdown(Option, SelectedFlowTypes)
    end
})
Sections.FlowTab:AddSlider('MinFlowPercentageSlider', {
    Text = 'Min Flow %',
    Default = 0,
    Min = 0,
    Max = 20,
    Rounding = 1,
    Compact = false,
    Callback = function(Boost)
        getgenv().MinSelectedFlowPercentage = Boost
    end
})

local YenValue = string.gsub(game:GetService("Players").LocalPlayer.PlayerGui.Menu.CurrencyHolder.Holder.Yen.Text, "%D", "")
local oldcallout = game:GetService("Players").LocalPlayer.PlayerGui.Menu.Settings.CalloutsSettingsFrame.CalloutsScrollingFrame.TopRight.List.TopRight.OptionInput.Text
Sections.Info:AddToggle('InfYenToggle', {
    Text = 'Infinite yen',
    Default = false,
    Tooltip = 'Rollback',
    Callback = function(Value)
        local rollbackChk = getgenv().InfYen or false
        getgenv().InfYen = Value
        if getgenv().InfYen then
            local args = {
                "TopRight\255",
                "TopRight"
            }
            game:GetService("ReplicatedStorage"):WaitForChild("RSPackageFolder"):WaitForChild("Remotes"):WaitForChild("Functions"):WaitForChild("CustomCalloutsEdit"):FireServer(unpack(args))
            while getgenv().InfYen do task.wait()
                if getgenv().AutoSpin and (tonumber(YenValue) < 2500 or tonumber(YenValue) <= getgenv().KeepMoney) then
                    queueteleport("loadstring(game:HttpGet('https://raw.githubusercontent.com/vevogy/vvvoo/refs/heads/main/README.md'))()")
                    if #game.Players:GetPlayers() <= 1 then
                        MyPlayer:Kick('\nRejoining...')
                        wait()  
                        TeleportService:Teleport(game.PlaceId, MyPlayer)
                    else
                        TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, MyPlayer)
                    end
                end
            end
        else
            if rollbackChk then
                local args = {
                    tostring(oldcallout),
                    "TopRight"
                }
                game:GetService("ReplicatedStorage"):WaitForChild("RSPackageFolder"):WaitForChild("Remotes"):WaitForChild("Functions"):WaitForChild("CustomCalloutsEdit"):FireServer(unpack(args))
            end
        end
    end
})
Sections.Info:AddSlider('KeepMoneySlider', {
    Text = 'How much money to keep before rejoining with rollback',
    Default = 1500,
    Min = 0,
    Max = tonumber(YenValue),
    Rounding = 0,
    Compact = false,
    Callback = function(Boost)
        getgenv().KeepMoney = Boost
    end
})

function AutoSpin()
    local timeout = 0
    while not Options.FirstWeaponsDropdown and not Options.SecondWeaponsDropdown and not Options.FlowTypeDropdown and not Options.HeightsDropdown and timeout < 50 do
        task.wait(0.1)
        timeout = timeout + 1
    end

    if not Options.FirstWeaponsDropdown and not Options.SecondWeaponsDropdown and not Options.FlowTypeDropdown and not Options.HeightsDropdown then
        Library:Notify("Critical Error: Dropdowns failed to load!")
        return
    end

    while getgenv().AutoSpin do
        task.wait(0.3)

        UpdateDropdown(Options.FirstWeaponsDropdown.Value, FirstWeapons)
        UpdateDropdown(Options.SecondWeaponsDropdown.Value, SecondWeapons)
        UpdateDropdown(Options.FlowTypeDropdown.Value, SelectedFlowTypes)
        UpdateDropdown(Options.HeightsDropdown.Value, SelectedHeights)

        local currentWeapon = MyPlayer:GetAttribute("WEAPON")
        local currentSecondWeapon = MyPlayer:GetAttribute("WEAPON_2")
        local flowAttr = MyPlayer:GetAttribute("FLOWBUFF")
        local flowType, percentStr = flowAttr:match("^(%S+)%s+(%d+%.?%d*)%%$")
        local percent = tonumber(percentStr)
        local MyProperHeight = ProperHeight(MyPlayer:GetAttribute("HEIGHT"))


        local needsWeapon = #FirstWeapons > 0 and not table.find(FirstWeapons, currentWeapon)
        local needsSecondWeapon = #SecondWeapons > 0 and not table.find(SecondWeapons, currentSecondWeapon)
        local needsFlow = #SelectedFlowTypes > 0 and not table.find(SelectedFlowTypes, flowType)
        if table.find(SelectedFlowTypes, flowType) then needsFlow = percent < getgenv().MinSelectedFlowPercentage end
        local needsHeight = #SelectedHeights > 0 and not table.find(SelectedHeights, MyProperHeight)

        if needsWeapon and tonumber(YenValue) > 2499 then
            local args = {
                [1] = "WEAPON",
                [2] = true,
                [4] = "1000"
                }
            game:GetService("ReplicatedStorage").RSPackageFolder.Remotes.Functions.Roll:InvokeServer(unpack(args))
        else
            Options.FirstWeaponsDropdown:SetValue({})
        end
        if needsFlow and tonumber(YenValue) > 2499 then
            local args = {
                [1] = "FLOWBUFF",
                [2] = true,
                }
            game:GetService("ReplicatedStorage").RSPackageFolder.Remotes.Functions.Roll:InvokeServer(unpack(args))
        else
            Options.FlowTypeDropdown:SetValue({})
        end
        if needsSecondWeapon and tonumber(YenValue) > 2499 then
            local args = {
                [1] = "WEAPON_2",
                [2] = true,
                [4] = "1000"
                }
            game:GetService("ReplicatedStorage").RSPackageFolder.Remotes.Functions.Roll:InvokeServer(unpack(args))
        else
            Options.SecondWeaponsDropdown:SetValue({})
        end
        if needsHeight and tonumber(YenValue) > 2499 then
            local args = {
                [1] = "HEIGHT",
                [2] = true,
                }
            game:GetService("ReplicatedStorage").RSPackageFolder.Remotes.Functions.Roll:InvokeServer(unpack(args))
        else
            Options.HeightsDropdown:SetValue({})
        end
    if tonumber(YenValue) > 2499 and not needsWeapon and not needsSecondWeapon and not needsFlow and not needsHeight then
            table.clear(FirstWeapons)
            table.clear(SecondWeapons)
            table.clear(SelectedFlowTypes)
            getgenv().AutoSpin = false
            if Toggles.AutoSpinToggle then
                Toggles.AutoSpinToggle:SetValue(false)
            end
            Library:Notify("AutoSpin finished")
            break
    elseif tonumber(YenValue) < 2499 then
            getgenv().AutoSpin = false
            if Toggles.AutoSpinToggle then
                Toggles.AutoSpinToggle:SetValue(false)
            end
            Library:Notify("youre too broke to spin, use rollback")
            break
        end
    end
end

Sections.Info:AddToggle('AutoSpinToggle', {
    Text = 'Enable autospin',
    Default = false,
    Tooltip = 'Enables AutoSpin for everything',
    Callback = function(Value)
        getgenv().AutoSpin = Value
        if getgenv().AutoSpin then
            task.spawn(AutoSpin)
        end
    end
})

--[[local CodeButton = Sections.Info:AddButton({
    Text = 'Redeem codes',
    Func = function()
            local a = {"SPIKEDMAS", "1MILVISITS", "20KFAVS", "5KLIKES", "SPIKEDPATCH1", "MATCHQUEUES", "SRY4SHUTDOWN", "AUTOSBUGFIXES", "25KFAVS", "10KLIKES", "UPDATE2", "BEACH", "MATCHQUEUES", "HOTFIX1", "10KSUBS", "VALENTINESDAY", "30KFAV", "SEASON1FINALS", "LEAGUEFINALS", "SPIKEDLEAGUE", "UPDATE3", "SLOTS", "ACE", "SLOTFIXES1", "SEASON1FINALS", "SLOTS", "SPIKEDLEAGUE", "UPDATE3", "DATALOSS", "10KSUBS", "OFFICIALLEAGUE", "15KLIKES", "10MILVISITS", "SPIKEDXMEDAL", "35KFAV", "UPDATE5", "GAMER", "PROUDSAVE", "ANALYTIC", "TY4SUPPORT", "15KLIKES", "10MILVISITS", "35KFAV", "UPDATE5", "GAMER", "PROUDSAVE", "ANALYTIC", "TY4SUPPORT", "SPIKEDXMEDAL2", "NEWCODE", "OWL", "SECONDWIND", "CLUTCH", "GLUTTON", "STOPSET", "BALANCINGPATCHES", "TOTODEV", "MORESLOTS", "ZONELINES", "ZONETYPES", "BIGUPDATE6", "SORRYKIMA", "NOTHINGHAPPENEDON10/4/25", "SORRYFORDELAY6", "KIMA"}
            for _, itemName in pairs(a) do
                game:GetService("ReplicatedStorage").RSPackageFolder.Remotes.Functions.Codes:InvokeServer(itemName)
            end
    end,
    DoubleClick = false,
    Tooltip = 'Redeem all codes'
})]]

--[[local ServeButton = Sections.Spike:AddButton({
    Text = 'Serve',
    Func = function()
        if not MyChar:FindFirstChild("HeldBall") then
            Library:Notify("You need to have a ball in your hand to serve")
        else
            if MyHRP.CFrame.Z>0 then
                side = 95
                vector = Vector3.new(0, 0, -0.00255)
            else
                side = -95
                vector = Vector3.new(0, 0, 0.00255)
            end

            MyHRP.CFrame = CFrame.new(MyHRP.CFrame.X, MyHRP.CFrame.Y, side)
            local anim = playAnimation(71352042781597)
            anim:Play()

            task.wait(1.4)
            game.ReplicatedStorage.RSPackageFolder.Remotes.Functions:WaitForChild("ThrowBall"):FireServer(vector, 5000, "FLOATSERVE", game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame)
        end
    end,
    DoubleClick = false,
    Tooltip = 'Serves the ball'
})]]

local RejoinButton = Sections.Player:AddButton({
	Text = 'Rejoin',
	Func = function()
		if #game.Players:GetPlayers() <= 1 then
			MyPlayer:Kick('\nRejoining...')
			wait()
			TeleportService:Teleport(game.PlaceId, MyPlayer)
		else
			TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, MyPlayer)
		end
	end,
	DoubleClick = false,
    Tooltip = 'Rejoins the same server'
})
--[[Sections.Build:AddLabel("Yen:")
local YenLabel = Sections.Build:AddLabel(YenValue .. "¥")
local FirstWeaponLabel = Sections.Build:AddLabel("First Weapon: " .. MyPlayer:GetAttribute("WEAPON"))
local SecondWeaponLabel = Sections.Build:AddLabel("Second Weapon: " .. MyPlayer:GetAttribute("WEAPON_2"))
local HeightLabel = Sections.Build:AddLabel("Height: " .. ProperHeight(MyPlayer:GetAttribute("HEIGHT")))
local FlowBuffLabel = Sections.Build:AddLabel("Flow Buff: " .. (MyPlayer:GetAttribute("FLOWBUFF")))
local FlowLabel = Sections.Flow:AddLabel("Flow:"..MyPlayer.Backpack.Flow.Value)
YenValue.Changed:Connect(function()
    YenLabel:SetText(YenValue .. "¥")
end)
MyPlayer:GetAttributeChangedSignal("WEAPON"):Connect(function()
    FirstWeaponLabel:SetText("First weapon is " .. MyPlayer:GetAttribute("WEAPON"))
end)
MyPlayer:GetAttributeChangedSignal("WEAPON_2"):Connect(function()
    SecondWeaponLabel:SetText("Second weapon is " .. MyPlayer:GetAttribute("WEAPON_2"))
end)
MyPlayer:GetAttributeChangedSignal("HEIGHT"):Connect(function()
    HeightLabel:SetText("Height: " .. ProperHeight(MyPlayer:GetAttribute("HEIGHT")))
end)
MyPlayer:GetAttributeChangedSignal("FLOWBUFF"):Connect(function()
    FlowBuffLabel:SetText("Flow Buff: " .. (MyPlayer:GetAttribute("FLOWBUFF")))
end)
MyPlayer.Backpack.Flow.Changed:Connect(function()
    FlowLabel:SetText("Flow:"..MyPlayer.Backpack.Flow.Value)
end)]]
Sections.Menu:AddToggle('TogglesToggle', {
	Text = 'Show keybinds',
	Default = true,
	Tooltip = 'Shows keybind toggles',
	Callback = function(Value)
		if Value then
			Library.KeybindFrame.Visible = true
		else
			Library.KeybindFrame.Visible = false
		end		
	end
})
Library.KeybindFrame.Visible = Toggles.TogglesToggle.Value
Sections.Menu:AddButton('Unload', function() Library:Unload() end)
Sections.Menu:AddLabel('Menu bind'):AddKeyPicker('MenuKeybind', { Default = 'End', NoUI = true, Text = 'Menu keybind' })
Library.ToggleKeybind = Options.MenuKeybind
ThemeManager:SetLibrary(Library)
SaveManager:SetLibrary(Library)

SaveManager:IgnoreThemeSettings()
SaveManager:SetIgnoreIndexes({ 'MenuKeybind' })

ThemeManager:SetFolder('Vevo Hub')
SaveManager:SetFolder('Vevo Hub/Spiked')

SaveManager:BuildConfigSection(Tabs['UI Settings'])
ThemeManager:ApplyToTab(Tabs['UI Settings'])

SaveManager:LoadAutoloadConfig()
    
getgenv().MinSelectedFlowPercentage = Options.MinFlowPercentageSlider.Value
getgenv().KeepMoney = Options.KeepMoneySlider.Value
--[[getgenv().MaxSelectedFlowPercentage = Options.MaxFlowPercentageSlider.Value
getgenv().SpikePower = Options.SpikePowerSlider.Value]]
