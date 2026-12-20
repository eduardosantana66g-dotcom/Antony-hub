local P,W,L,RS,U,SS,TS,TC,R=game:GetService("Players"),game:GetService("Workspace"),game:GetService("Lighting"),game:GetService("RunService"),game:GetService("UserInputService"),game:GetService("SoundService"),game:GetService("TeleportService"),game:GetService("TextChatService"),game:GetService("ReplicatedStorage")
local LP=P.LocalPlayer
local Sp,Wt,pcF,ti,tr,tc,fl,v3,cf,u2,c3=task.spawn,task.wait,pcall,table.insert,table.remove,table.clear,math.floor,Vector3.new,CFrame.new,UDim2.new,Color3.fromRGB
local Rf=loadstring(game:HttpGet("https://sirius.menu/rayfield"))()
local function N(t,c,d)Rf:Notify({Title="antonybydiaz",Content=tostring(c or ""),Duration=d or 3})end
local function FO(o)return type(o)=="table"and o[1]or o end
local function CH()return LP.Character end
local function HRP()local c=CH()return c and c:FindFirstChild("HumanoidRootPart")end
local function HUM()local c=CH()return c and c:FindFirstChild("Humanoid")end
local Win=Rf:CreateWindow({Name="antonybydiaz",LoadingTitle="antonybydiaz • Brookhaven",LoadingSubtitle="Carregando...",ConfigurationSaving={Enabled=false},KeySystem=false})
local function B(t,n,cb)t:CreateButton({Name=n,Callback=cb})end
local function T(t,n,df,cb)t:CreateToggle({Name=n,CurrentValue=df,Callback=cb})end
local function Sl(t,n,mi,ma,ic,df,sf,cb)t:CreateSlider({Name=n,Range={mi,ma},Increment=ic,Suffix=sf or "",CurrentValue=df,Callback=cb})end
local function Inp(t,n,ph,cb)t:CreateInput({Name=n,PlaceholderText=ph,RemoveTextAfterFocusLost=false,Callback=cb})end
local function Sec(t,n)t:CreateSection(n)end
local function Drp(t,n,op,df,cb)return t:CreateDropdown({Name=n,Options=op,CurrentOption={df},MultipleOptions=false,Callback=cb})end
local function Chat(m)
local ok,res=pcF(function()
if TC.ChatVersion==Enum.ChatVersion.TextChatService then
local ch=TC:FindFirstChild("TextChannels")local g=ch and(ch:FindFirstChild("RBXGeneral")or ch:GetChildren()[1])
if g then g:SendAsync(m)return true end
else
local ev=R:FindFirstChild("DefaultChatSystemChatEvents")local s=ev and ev:FindFirstChild("SayMessageRequest")
if s then s:FireServer(m,"All")return true end
end
return false
end)
N("Chat",(ok and res)and"Enviado para todos."or"Bloqueado/rate limit.")
end
local T1=Win:CreateTab("Principal",4483362458)
Sec(T1,"Veículos (Brookhaven)")
local function Unseat()local h=HUM()if h then pcF(function()h.Sit=false h.Jump=true end)end end
local VC={} local sc=false
local function VV(m)
if not m or not m:IsA("Model")or(m.Parent~=W and not m.Parent:IsA("Folder"))or P:GetPlayerFromCharacter(m)or m:FindFirstChildOfClass("Humanoid")then return end
local vs=m:FindFirstChildWhichIsA("VehicleSeat")if not vs or vs.Anchored then return end
local nm=m.Name:lower()if nm:find("house")or nm:find("arcade")or nm:find("build")or nm:find("door")or nm:find("chair")or nm:find("sofa")or nm:find("bed")or nm:find("gate")then return end
local pcn,un=0,0 local mn,mx=v3(1e9,1e9,1e9),v3(-1e9,-1e9,-1e9)
for _,d in ipairs(m:GetDescendants())do if d:IsA("BasePart")then pcn+=1 if pcn>250 then return end if not d.Anchored then un+=1 end local p=d.Position mn=v3(math.min(mn.X,p.X),math.min(mn.Y,p.Y),math.min(mn.Z,p.Z))mx=v3(math.max(mx.X,p.X),math.max(mx.Y,p.Y),math.max(mx.Z,p.Z))end end
if pcn<5 or un<2 then return end local sz=mx-mn if math.max(sz.X,sz.Y,sz.Z)>60 then return end
local wh=false for _,d in ipairs(m:GetDescendants())do if d:IsA("BasePart")then local dn=d.Name:lower()if dn:find("wheel")or dn:find("tire")then wh=true break end end end
local key=nm:find("car")or nm:find("jeep")or nm:find("moto")or nm:find("truck")or nm:find("van")or nm:find("bus")or nm:find("bike")or nm:find("taxi")or nm:find("sport")or nm:find("sedan")or nm:find("suv")or nm:find("boat")or nm:find("heli")or nm:find("police")or nm:find("ambulance")
if not(wh or key or vs.Name:lower():find("drive")or vs.Name:lower():find("vehicle"))then return end
return vs
end
local function Scan(cb)
if sc then return end sc=true N("Carros","Escaneando...")
Sp(function()
tc(VC) local st={W} local n=0
while #st>0 do
local o=tr(st)
if o==W or o:IsA("Folder")then for _,c in ipairs(o:GetChildren())do ti(st,c)end
elseif o:IsA("Model")then if VV(o)then ti(VC,o)end end
n+=1 if n%150==0 then Wt()end
end
sc=false N("Carros","Encontrados: "..#VC) if cb then cb()end
end)
end
local function GV()
local t={} local h=HRP() local hp=h and h.Position or v3() local mh=HUM()
for _,m in ipairs(VC)do if m.Parent then local vs=VV(m)if vs and(not vs.Occupant or vs.Occupant==mh)then ti(t,{m=m,s=vs,d=(vs.Position-hp).Magnitude})end end end
table.sort(t,function(a,b)return a.d<b.d end)return t
end
local function MV(m,off)
if not m or not m.Parent then return false end
local h=HRP()if not h then return false end
local vs=VV(m)if not vs then return false end
m.PrimaryPart=vs
for _,v in ipairs(m:GetDescendants())do if v:IsA("BasePart")and not v.Anchored then pcF(function()v:SetNetworkOwner(LP)end)end end
local cfx=h.CFrame*off local ok=pcF(function()m:PivotTo(cfx)end)
if not ok then pcF(function()vs.CFrame=cfx end)end
for _,v in ipairs(m:GetDescendants())do if v:IsA("BasePart")and not v.Anchored then pcF(function()v.AssemblyLinearVelocity=v3()v.AssemblyAngularVelocity=v3()end)end end
return ok
end
local VM={} local VD
local function RD()
local l=GV() local op={} VM={}
for i,d in ipairs(l)do if i>30 then break end local lb=d.m.Name.." | "..fl(d.d).."m (#"..i..")" ti(op,lb)VM[lb]=d.m end
if #op==0 then op={"Nenhum carro livre"}end
pcF(function()VD:Refresh(op,op[1])end)
end
local function ES(cb)if #VC==0 then Scan(cb)else cb()end end
local HC,HOff,HO=nil,cf(0,2.5,-18),false
local function DP(m)
if not m or not m.Parent then return N("Carro","Carro inválido.")end
Unseat() local ok=MV(m,HOff) HC=m Wt(0.12) Unseat()
N("Carro",ok and("Puxado: "..m.Name)or"Não foi possível puxar.")
end
VD=Drp(T1,"Lista de Carros",{"Clique em Escanear"},"Clique em Escanear",function()end)
B(T1,"Escanear Carros",function()Scan(RD)end)
B(T1,"Puxar Carro Mais Próximo",function()
Unseat() ES(function()
local l=GV()if #l==0 then return N("Carro","Nenhum carro livre.")end
DP(l[1].m) RD()
end)
end)
B(T1,"Puxar Carro Selecionado",function()
local s=VD.CurrentOption s=type(s)=="table"and s[1]or s local m=VM[s]
if not m or not m.Parent then return N("Carro","Escaneie e escolha um carro.")end
DP(m)
end)
local CQ=""
Inp(T1,"Carro por Nome ou Nº","Ex: Jeep ou 1",function(t)CQ=t end)
B(T1,"Puxar por Nome/Nº",function()
if CQ=="" then return N("Carro","Digite nome ou número.")end
Unseat() ES(function()
local l=GV() local num=tonumber(CQ) local m=nil
if num and l[num]then m=l[num].m
else local q=CQ:lower()for _,d in ipairs(l)do if d.m.Name:lower():find(q,1,true)then m=d.m break end end end
if not m then return N("Carro","Não encontrado.")end
DP(m) RD()
end)
end)
B(T1,"Puxar Todos os Carros (até 6)",function()
Unseat() ES(function()
local l=GV() local h=HRP()if not h then return end local c=0
for i,d in ipairs(l)do
if i>6 then break end
local r=fl((i-1)/3)local col=(i-1)%3
MV(d.m,cf((col-1)*13,2.5,-22-r*15)) c+=1
end
N("Carros","Puxados: "..c)
end)
end)
local HTg
HTg=T(T1,"Segurar Carro (Anti-Reset)",false,function(s)HO=s if not s then HC=nil end end)
B(T1,"Parar de Segurar Carro",function()HO=false HC=nil pcF(function()HTg:Set(false)end)N("Carro","Segurar desligado.")end)
Sp(function()while true do Wt(0.3)if HO and HC and HC.Parent then local vs=HC:FindFirstChildWhichIsA("VehicleSeat")local hm=HUM()if vs and hm and vs.Occupant~=hm then local h=HRP()if h then pcF(function()HC:PivotTo(h.CFrame*HOff)end)end else HC=nil end end end end)
Sec(T1,"Teleportes")
local TPs={["Spawn"]="spawnlocation",["Escola"]="school",["Hospital"]="hospital",["Banco"]="bank",["Delegacia"]="police",["Loja"]="store",["Praia"]="beach",["Parque"]="park"}
local TPList={} for k in pairs(TPs)do ti(TPList,k)end table.sort(TPList)
local function TP(kw)
local c,h=CH(),HRP()if not c or not h then return end
if kw=="spawnlocation"then local s=W:FindFirstChildOfClass("SpawnLocation")if s then c:PivotTo(s.CFrame+v3(0,5,0))return N("TP","Spawn")end end
for _,o in ipairs(W:GetDescendants())do if o:IsA("BasePart")and o.Name:lower():find(kw)then c:PivotTo(cf(o.Position+v3(0,5,0)))return N("TP","Indo: "..o.Name)end end
N("TP","Não encontrado.")
end
Drp(T1,"Local de TP",TPList,"Spawn",function(o)local k=TPs[FO(o)]if k then TP(k)end end)
Sec(T1,"Admin / Chat")
B(T1,"Anunciar: Sou Admin",function()Chat("[ADMIN] "..LP.DisplayName.." é admin do servidor!")end)
B(T1,"Anunciar: Reinício em 1 min",function()Chat("[ADMIN] Servidor reinicia em 1 minuto!")end)
local AdmMsg=""
Inp(T1,"Mensagem Admin","Digite...",function(t)AdmMsg=t end)
B(T1,"Enviar Msg Admin",function()if AdmMsg==""then return N("Admin","Digite algo.")end Chat("[ADMIN] "..AdmMsg)end)
Sec(T1,"Utilidades")
local AA=false
T(T1,"Anti-AFK",false,function(s)AA=s end)
B(T1,"Resetar Personagem",function()local h=HUM()if h then h.Health=0 N("Reset","Feito.")end end)
B(T1,"Rejoin",function()N("Rejoin","Reconectando...")TS:Teleport(game.PlaceId,LP)end)
Sp(function()while true do Wt(60)if AA then pcF(function()local c=W.CurrentCamera if c then c.CFrame=c.CFrame*CFrame.Angles(0,math.rad(1),0)end end)pcF(function()local v=game:GetService("VirtualUser")if v then v:CaptureController()v:ClickButton2(Vector2.new())end end)end end end)
local T2=Win:CreateTab("Zoeira",4483362458)
Sec(T2,"Músicas / Memes / Jogos")
local Msc=nil local Vol=2 local Loop=true
local Tracks={["Nenhum"]=0,["Meme - Taco"]=9046858634,["Meme - Rickroll"]=5153034934,["Meme - Bass"]=1837841026,["Meme - Bruh"]=2750677752,["Jogo - Suspense"]=6792363199,["Jogo - Synth"]=142376088,["Jogo - Undertale"]=7070908631,["Piano"]=1848354536}
local TrList={} for k in pairs(Tracks)do ti(TrList,k)end table.sort(TrList)
local function StopM()if Msc then pcF(function()Msc:Stop()Msc:Destroy()end)Msc=nil end end
local function PlayM(id,label)
StopM() if not id or id<=0 then return N("Música","Parada.")end
local s=Instance.new("Sound")s.Name="antony_Music"s.SoundId="rbxassetid://"..tostring(id)s.Volume=Vol s.Looped=Loop s.Parent=SS Msc=s
if not pcF(function()SS:PlayLocalSound(s)end)then pcF(function()s:Play()end)end
N("Música","Tocando: "..tostring(label or id))
end
Drp(T2,"Escolher Música",TrList,"Nenhum",function(o)local k=FO(o)local id=Tracks[k]if id then PlayM(id,k)end end)
local CustomM=""
Inp(T2,"ID Personalizado","ID numérico",function(t)CustomM=t end)
B(T2,"Tocar ID",function()local id=tonumber(CustomM)if not id then return N("Música","ID inválido.")end PlayM(id,"Custom "..id)end)
Sl(T2,"Volume",0,10,0.5,2,"",function(v)Vol=v if Msc then Msc.Volume=v end end)
T(T2,"Loop",true,function(s)Loop=s if Msc then Msc.Looped=s end end)
B(T2,"Parar Música",function()StopM()N("Música","Parada.")end)
B(T2,"Tentar Áudio Global",function()
local id=tonumber(CustomM)if not id then return N("Global","Coloque ID primeiro.")end
local ok=false
for _,o in ipairs(R:GetDescendants())do if o:IsA("RemoteEvent")then local n=o.Name:lower()if n:find("radio")or n:find("music")or n:find("sound")or n:find("boombox")then pcF(function()o:FireServer(id)end)ok=true break end end end
N("Global",ok and"Enviado pelos remotes."or"Sem remote; use rádio do jogo.")
end)
Sec(T2,"Letreiro na Cabeça")
local HG=false local HT="antonybydiaz" local HB=nil local HL=nil
local function UpdHB()
local h=CH()and CH():FindFirstChild("Head")if not h then return end
if not HG then if HB then pcF(function()HB:Destroy()end)HB=nil HL=nil end return end
if not HB or HB.Parent~=h then
if HB then pcF(function()HB:Destroy()end)end
HB=Instance.new("BillboardGui")HB.Name="antony_HB"HB.Size=u2(0,260,0,70)HB.StudsOffset=v3(0,3,0)HB.AlwaysOnTop=true HB.Parent=h
HL=Instance.new("TextLabel")HL.Size=u2(1,0,1,0)HL.BackgroundTransparency=0.35 HL.BackgroundColor3=c3(0,0,0)HL.TextColor3=c3(0,255,255)HL.TextScaled=true HL.Font=Enum.Font.GothamBlack HL.Text=HT HL.Parent=HB
elseif HL then HL.Text=HT end
end
T(T2,"Ativar Letreiro",false,function(s)HG=s UpdHB()end)
Inp(T2,"Texto Letreiro","Texto...",function(t)HT=(t~=""and t or"antonybydiaz")UpdHB()end)
local GT=""
Inp(T2,"Texto Global Chat","Ex: antonybydiaz!",function(t)GT=t end)
B(T2,"Enviar no Chat Global",function()if GT==""then return N("Chat","Digite texto.")end Chat(GT)end)
local T3=Win:CreateTab("Movimento",4483362458)
local Spd=16 local Jmp=50 local FlyOn=false local NoClip=false local InfJmp=false
local function ApplyStats()local h=HUM()if h then h.WalkSpeed=Spd h.UseJumpPower=true h.JumpPower=Jmp end end
LP.CharacterAdded:Connect(function()Wt(1)ApplyStats()if HG then Wt(0.5)UpdHB()end end)
RS.Heartbeat:Connect(function()local h=HUM()if h then if h.WalkSpeed~=Spd then h.WalkSpeed=Spd end if h.UseJumpPower and h.JumpPower~=Jmp then h.JumpPower=Jmp end end end)
Sl(T3,"WalkSpeed",16,250,1,16,"",function(v)Spd=v ApplyStats()end)
Sl(T3,"JumpPower",50,300,1,50,"",function(v)Jmp=v ApplyStats()end)
local FBV,FlyingBG,FConn
local function StopFly()local h=HUM()if h then h.PlatformStand=false end if FConn then FConn:Disconnect()FConn=nil end if FBV then FBV:Destroy()FBV=nil end if FlyingBG then FlyingBG:Destroy()FlyingBG=nil end end
local function StartFly()
local c=CH()local h=c and c:FindFirstChild("HumanoidRootPart")local hm=c and c:FindFirstChildOfClass("Humanoid")if not h or not hm then return end
hm.PlatformStand=true
FBV=Instance.new("BodyVelocity")FBV.MaxForce=v3(math.huge,math.huge,math.huge)FBV.Velocity=v3(0,0,0)FBV.Parent=h
FlyingBG=Instance.new("BodyGyro")FlyingBG.MaxTorque=v3(math.huge,math.huge,math.huge)FlyingBG.P=10000 FlyingBG.CFrame=h.CFrame FlyingBG.Parent=h
FConn=RS.RenderStepped:Connect(function()
local cam=W.CurrentCamera if not cam then return end
local m=v3(0,0,0)
if U:IsKeyDown(Enum.KeyCode.W)then m+=cam.CFrame.LookVector end
if U:IsKeyDown(Enum.KeyCode.S)then m-=cam.CFrame.LookVector end
if U:IsKeyDown(Enum.KeyCode.A)then m-=cam.CFrame.RightVector end
if U:IsKeyDown(Enum.KeyCode.D)then m+=cam.CFrame.RightVector end
if U:IsKeyDown(Enum.KeyCode.Space)then m+=v3(0,1,0)end
if U:IsKeyDown(Enum.KeyCode.LeftShift)then m-=v3(0,1,0)end
if hm.MoveDirection.Magnitude>0 then m+=(cam.CFrame.LookVector*hm.MoveDirection.Z)+(cam.CFrame.RightVector*hm.MoveDirection.X)end
if FBV and FlyingBG then FBV.Velocity=m*(Spd+20)FlyingBG.CFrame=cam.CFrame end
end)
end
T(T3,"Fly (Voo)",false,function(s)FlyOn=s if s then StartFly()else StopFly()end end)
local NCConn
T(T3,"Noclip",false,function(s)
NoClip=s
if s then if not NCConn then NCConn=RS.Stepped:Connect(function()if not NoClip then return end local c=CH()if c then for _,v in ipairs(c:GetDescendants())do if v:IsA("BasePart")then v.CanCollide=false end end end end)end
else if NCConn then NCConn:Disconnect()NCConn=nil end local c=CH()if c then for _,v in ipairs(c:GetDescendants())do if v:IsA("BasePart")then v.CanCollide=true end end end end
end)
U.JumpRequest:Connect(function()if InfJmp then local h=HUM()if h then h:ChangeState(Enum.HumanoidStateType.Jumping)end end end)
T(T3,"Pulo Infinito",false,function(s)InfJmp=s end)
local T4=Win:CreateTab("Visual",4483362458)
local Cam=W.CurrentCamera
local DefFOV=Cam and Cam.FieldOfView or 70
local FOVv=DefFOV
RS.Heartbeat:Connect(function()local c=W.CurrentCamera if c and math.abs(c.FieldOfView-FOVv)>0.5 then c.FieldOfView=FOVv end end)
Sl(T4,"FOV",40,240,1,DefFOV,"°",function(v)FOVv=v local c=W.CurrentCamera if c then c.FieldOfView=v end end)
B(T4,"Resetar FOV",function()FOVv=DefFOV local c=W.CurrentCamera if c then c.FieldOfView=DefFOV end N("Visual","FOV resetado.")end)
local FBS=nil
T(T4,"Fullbright",false,function(s)
if s then
if not FBS then FBS={Brightness=L.Brightness,ClockTime=L.ClockTime,Ambient=L.Ambient,OutdoorAmbient=L.OutdoorAmbient,FogEnd=L.FogEnd,GlobalShadows=L.GlobalShadows}end
L.Brightness=3 L.ClockTime=14 L.Ambient=c3(175,175,175)L.OutdoorAmbient=c3(175,175,175)L.FogEnd=100000 L.GlobalShadows=false
elseif FBS then for k,v in pairs(FBS)do pcF(function()L[k]=v end)end FBS=nil end
end)
T(T4,"Sem Sombras",false,function(s)pcF(function()L.GlobalShadows=not s end)end)
N("antonybydiaz","Script carregado! Carros corrigidos.",5)
