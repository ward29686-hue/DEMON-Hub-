local library = loadstring(game:HttpGet("https://raw.githubusercontent.com/YoshiroScripts/Wspwsp/refs/heads/main/Decode", true))() local window
= library:AddWindow("DEMON HUB | PUBLIC", { main_color = Color3.fromRGB(255, 0, 0), min_size = Vector2.new(700, 700), can_resize = true, }) local
AutoFarm = window:AddTab("Farms") AutoFarm:AddLabel("Farming Features") local autoEatEnabled = false local function eatProteinEgg() local player
= game.Players.LocalPlayer local backpack = player:WaitForChild("Backpack") local character = player.Character or player.CharacterAdded:Wait() local
egg = backpack:FindFirstChild("Protein Egg") if egg then egg.Parent = character30 pcall(function() egg:Activate() end) end end task.spawn(function()
while true do if autoEatEnabled then eatProteinEgg() task.wait(1800) else task.wait(1) end end end) AutoFarm:AddSwitch("Auto Eat Egg",
function(state) autoEatEnabled = state end) local repToggle = false AutoFarm:AddSwitch("Auto Farm (Equip Any tool)", function(state) repToggle =
state while repToggle do local args = { "rep" } game:GetService("Players").LocalPlayer:WaitForChild("muscleEvent"):FireServer(unpack(args))
task.wait(0.2) end end) local folder1 = AutoFarm:AddFolder("Tools") local weightOn = false folder1:AddSwitch("Weight", function(bool) weightOn = bool
task.spawn(function() while weightOn do local tool = game.Players.LocalPlayer.Backpack:FindFirstChild("Weight") if tool then tool.Parent =
game.Players.LocalPlayer.Character end task.wait(0.1) end end) end) local pushupsOn = false folder1:AddSwitch("Pushups", function(bool)
pushupsOn = bool task.spawn(function() while pushupsOn do local tool = game.Players.LocalPlayer.Backpack:FindFirstChild("Pushups") if tool then
tool.Parent = game.Players.LocalPlayer.Character end task.wait(0.1) end end) end) local handstandOn = false folder1:AddSwitch("Handstand",
function(bool) handstandOn = bool task.spawn(function() while handstandOn do local tool =
game.Players.LocalPlayer.Backpack:FindFirstChild("Handstand") if tool then tool.Parent = game.Players.LocalPlayer.Character end task.wait(0.1) end
end) end) local situpsOn = false folder1:AddSwitch("Situps", function(bool) situpsOn = bool task.spawn(function() while situpsOn do local tool =
game.Players.LocalPlayer.Backpack:FindFirstChild("Situps") if tool then tool.Parent = game.Players.LocalPlayer.Character end task.wait(0.1) end end)
end) local function equipTool(toolName, character, backpack) local existingTool = character:FindFirstChildOfClass("Tool") if existingTool then
existingTool.Parent = backpack end local tool = backpack:FindFirstChild(toolName) or character:FindFirstChild(toolName) if tool and tool.Parent ~=
character then tool.Parent = character end end local function handleRock(rock, leftHand) if rock then rock.Size = Vector3.new(2, 1, 1)
rock.Transparency = 1 rock.CanCollide = false if rock:FindFirstChild("rockGui") then for _, v in pairs(rock.rockGui:GetChildren()) do v.Visible = false end
end for _, particle in ipairs({"rockEmitter", "hoopParticle", "lavaParticle"}) do if rock:FindFirstChild(particle) then rock[particle]:Destroy() end end
rock.CFrame = leftHand.CFrame local touchPart = rock:FindFirstChild("TouchPart") if touchPart then touchPart.CFrame = leftHand.CFrame local
fireTouch = Instance.new("RemoteEvent") fireTouch.Parent = rock fireTouch:FireServer(touchPart) end end end local fu
autoRockFarm(rockName, toggleVar) local player = game.Players.LocalPlayer local backpack = player:WaitForChild("Backpack") local character =
player.Character or player.CharacterAdded:Wait() local leftHand = character:WaitForChild("LeftHand") local rock =
game.Workspace.machinesFolder:FindFirstChild(rockName) rock = rock and rock:FindFirstChild("Rock") _G[toggleVar] = true while _G[toggleVar] do for
_, toolName in ipairs({"Punch", "Pushups"}) do equipTool(toolName, character, backpack) task.wait(0.05) end handleRock(rock, leftHand)
player:WaitForChild("muscleEvent"):FireServer("rep") task.wait(0.1) end end local Rock = window:AddTab("Rock") function gettool() for i, v in
pairs(game.Players.LocalPlayer.Backpack:GetChildren()) do if v.Name == "Punch" and game.Players.LocalPlayer.Character:FindFirstChild("Humanoid")
then game.Players.LocalPlayer.Character.Humanoid:EquipTool(v) end end game:GetService("Players").LocalPlayer.muscleEvent:FireServer("punch",
"leftHand") game:GetService("Players").LocalPlayer.muscleEvent:FireServer("punch", "rightHand") end Rock:AddSwitch("Tiny Rock", function(Value)
selectrock = "Tiny Island Rock" getgenv().autoFarm = Value task.spawn(function() while getgenv().autoFarm do task.wait() if not getgenv().autoFarm
then break end if game:GetService("Players").LocalPlayer.Durability.Value >= 0 then for i, v in
pairs(game:GetService("Workspace").machinesFolder:GetDescendants()) do if v.Name == "neededDurability" and v.Value == 0 and
game.Players.LocalPlayer.Character:FindFirstChild("LeftHand") and game.Players.LocalPlayer.Character:FindFirstChild("RightHand") then
firetouchinterest(v.Parent.Rock, game:GetService("Players").LocalPlayer.Character.RightHand, 0) firetouchinterest(v.Parent.R
game:GetService("Players").LocalPlayer.Character.RightHand, 1) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 0) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 1) gettool() end end end end end) end) Rock:AddSwitch("Starter Rock", function(Value)
selectrock = "Starter Island Rock" getgenv().autoFarm = Value task.spawn(function() while getgenv().autoFarm do task.wait() if not getgenv().autoFarm
then break end if game:GetService("Players").LocalPlayer.Durability.Value >= 100 then for i, v in
pairs(game:GetService("Workspace").machinesFolder:GetDescendants()) do if v.Name == "neededDurability" and v.Value == 100 and
game.Players.LocalPlayer.Character:FindFirstChild("LeftHand") and game.Players.LocalPlayer.Character:FindFirstChild("RightHand") then
firetouchinterest(v.Parent.Rock, game:GetService("Players").LocalPlayer.Character.RightHand, 0) firetouchinterest(v.Parent.R
game:GetService("Players").LocalPlayer.Character.RightHand, 1) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 0) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 1) gettool() end end end end end) end) Rock:AddSwitch("Legend Beach Rock",
function(Value) selectrock = "Legend Beach Rock" getgenv().autoFarm = Value task.spawn(function() while getgenv().autoFarm do task.wait() if not
getgenv().autoFarm then break end if game:GetService("Players").LocalPlayer.Durability.Value >= 5000 then for i, v in
pairs(game:GetService("Workspace").machinesFolder:GetDescendants()) do if v.Name == "neededDurability" and v.Value == 5000 and
game.Players.LocalPlayer.Character:FindFirstChild("LeftHand") and game.Players.LocalPlayer.Character:FindFirstChild("RightHand") then
firetouchinterest(v.Parent.Rock, game:GetService("Players").LocalPlayer.Character.RightHand, 0) firetouchinterest(v.Parent.R
game:GetService("Players").LocalPlayer.Character.RightHand, 1) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 0) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 1) gettool() end end end end end) end) Rock:AddSwitch("Frozen Rock", function(Value)
selectrock = "Frost Gym Rock" getgenv().autoFarm = Value task.spawn(function() while getgenv().autoFarm do task.wait() if not getgenv().autoFarm
then break end if game:GetService("Players").LocalPlayer.Durability.Value >= 150000 then for i, v in
pairs(game:GetService("Workspace").machinesFolder:GetDescendants()) do if v.Name == "neededDurability" and v.Value == 150000 and
game.Players.LocalPlayer.Character:FindFirstChild("LeftHand") and game.Players.LocalPlayer.Character:FindFirstChild("RightHand") then
firetouchinterest(v.Parent.Rock, game:GetService("Players").LocalPlayer.Character.RightHand, 0) firetouchinterest(v.Parent.R
game:GetService("Players").LocalPlayer.Character.RightHand, 1) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 0) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 1) gettool() end end end end end) end) Rock:AddSwitch("Mythical Rock", function(Value)
selectrock = "Mythical Gym Rock" getgenv().autoFarm = Value task.spawn(function() while getgenv().autoFarm do task.wait() if not
getgenv().autoFarm then break end if game:GetService("Players").LocalPlayer.Durability.Value >= 400000 then for i, v in
pairs(game:GetService("Workspace").machinesFolder:GetDescendants()) do if v.Name == "neededDurability" and v.Value == 400000 and
game.Players.LocalPlayer.Character:FindFirstChild("LeftHand") and game.Players.LocalPlayer.Character:FindFirstChild("RightHand") then
firetouchinterest(v.Parent.Rock, game:GetService("Players").LocalPlayer.Character.RightHand, 0) firetouchinterest(v.Parent.R
game:GetService("Players").LocalPlayer.Character.RightHand, 1) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 0) firetouchinterest(v.Parent.Roc
game:GetService("Players").LocalPlayer.Character.LeftHand, 1) gettool() end end end end end) end) Rock:AddSwitch("Eternal Rock", function(Value)
selectrock = "Eternal Gym Rock" getgenv().autoFarm = Value task.spawn(function() while getgenv().autoFarm do task.wait() if not getgenv().autoFarm
