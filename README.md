# Avatar-changer---source
This script is used to copy the avatar of any Roblox player using their user ID; it's not FE, so you could only use it for very specific things.
![1000052993](https://github.com/user-attachments/assets/9e4c7ce6-a769-4d04-b629-057414288ce6)
The default ID is that of a copycat player from Blecus.
**Enjoy**

_**Source:**_
```Luau
local Plr1 = game:GetService("Players")
local Me1 = Plr1.LocalPlayer
local TargetID = 8217011035 

local function Mor1(ID1)
    local Suc1, App1 = pcall(function()
        return Plr1:GetCharacterAppearanceAsync(ID1)
    end)
    
    if not Suc1 then
        return false
    end
    
    local Chr1 = Me1.Character
    if not Chr1 then return false end
    local Hum1 = Chr1:WaitForChild("Humanoid")
    
    for _, Itm1 in pairs(Chr1:GetChildren()) do
        if Itm1:IsA("Accessory") or Itm1:IsA("Shirt") or Itm1:IsA("Pants") or Itm1:IsA("CharacterMesh") or Itm1:IsA("BodyColors") then
            Itm1:Destroy()
        end
    end

    for _, Itm in pairs(App1:GetChildren()) do
        if Itm:IsA("Accessory") then
            local Acc = Itm:Clone()
            Hum1:AddAccessory(Acc)
        elseif Itm:IsA("Shirt") or Itm:IsA("Pants") or Itm:IsA("BodyColors") or Itm:IsA("CharacterMesh") then
            Itm:Clone().Parent = Chr1
        elseif Itm:IsA("SpecialMesh") and Chr1:FindFirstChild("Head") then
            if Chr1.Head:FindFirstChildOfClass("SpecialMesh") then
                Chr1.Head:FindFirstChildOfClass("SpecialMesh"):Destroy()
            end
            Itm:Clone().Parent = Chr1.Head
        end
    end

    if Chr1:FindFirstChild("Head") then
        if Chr1.Head:FindFirstChild("face") then 
            Chr1.Head.face:Destroy() 
        end
        
        local TargetFace = App1:FindFirstChild("face", true)
        if TargetFace then
            TargetFace:Clone().Parent = Chr1.Head
        end
        
        local Controls = App1:FindFirstChildOfClass("FaceControls", true)
        if Controls then
            if Chr1.Head:FindFirstChildOfClass("FaceControls") then
                Chr1.Head:FindFirstChildOfClass("FaceControls"):Destroy()
            end
            Controls:Clone().Parent = Chr1.Head
        end
    end

    task.wait(0.1)
    local Par1 = Chr1.Parent
    Chr1.Parent = nil
    Chr1.Parent = Par1

    return true
end

Me1.CharacterAdded:Connect(function()
    task.wait(0.5)
    Mor1(TargetID)
end)

if Me1.Character then
    Mor1(TargetID)
end
```
