* Samba檔案分享  (事實上就是 CIFS )

* samba 掛載指令
```
sudo mount -t cifs //<vpsa_ip_address>/<export_share> /mnt/<local_share>

mount -t cifs -o username=alex,passowrd=xxxx 裝置網址 /mnt 
smbmount -o username="smbuser",password="smbuser" //192.168.0.233/share /mnt/smb
```

* smba 設定範例

/etc/samba/smb.conf
```
[sokrates]                       
comment = Just share Sokrates directory #一些簡易說明
path = /sokrates_cn           #實際放行的目錄
public = no                        #要不要開放訪客進入 (當然不要)
browseable = yes             #要不要能夠被瀏覽到名稱(不是查看內容)
writable = yes                   #能否寫入 (smb 控制的)
create mode = 0777           #建立檔案的預設權限
directory mode = 0777        #建立目錄的預設權限
write list = smbuser             #哪個帳號或群組的用戶可以寫入
valid users = smbuser        #不是寫入權限，而是能用此資源的人(是否唯讀要看設定)
```

* 去掉註解
```
[sokrates]                       
comment = Just share Sokrates directory 
path = /sokrates_cn          
public = no                  
browseable = yes             
writable = yes               
create mode = 0777           
directory mode = 0777        
write list = smbuser         
valid users = smbuser      
```

* 重啟Samba
```
service smbd restart
```

* 檢查
```
 # netstat -tnl
 Active Internet connections (only servers)
 Proto Recv-Q Send-Q Local Address               Foreign Address             State
 tcp        0      0 0.0.0.0:139                 0.0.0.0:*                   LISTEN
 tcp        0      0 0.0.0.0:445                 0.0.0.0:*                   LISTEN
```

* 安裝
```
#apt-get install samba

```
* 新增Smbuser 使用者
```
# adduser smbuser --shell /bin/false
```
帳號用途為分享磁碟，所以應該不需有登入 Shell 和操作 Shell 需求。

將Smbuser 帳號新增到Samba
```
# smbpasswd -a smbuser
```
修改Samba設定檔
```
#nano  /etc/samba/smb.conf
```

最後加入下面這幾行後存檔離開。
```
[public]                          # 下面這個 public 名稱可以自行變更
path = /home/smbuser   # 這個是要分享的資料夾路徑
available = yes
valid users = smbuser    # 這個是可以使用這個分享資料夾的使用者，要具有 path 所指定的路徑的權限才行
read only = no
browseable = yes
public = yes
writable = yes
```

* 重啟Samba
```
#service smbd restart
```

以IP 位址是 192.168.1.88 為例，就可以用 smb://192.168.1.228/public 

* 檢查是否成功
```
#netstat -tnl
 Active Internet connections (only servers)
 Proto Recv-Q Send-Q Local Address               Foreign Address             State
 tcp        0      0 0.0.0.0:139                 0.0.0.0:*                   LISTEN
 tcp        0      0 0.0.0.0:445                 0.0.0.0:*                   LISTEN
```

***
1. 要注意上層資料夾是否有足夠的權限

2. Windows 上存取，直接在案總管（File Explorer）輸入分享資料夾位置, 再輸入登入帳密
```
\\192.168.1.19\share
```
3. [SMB：檔案和印表機共用連接埠應該開啟](https://learn.microsoft.com/zh-tw/windows-server/storage/file-server/best-practices-analyzer/smb-open-file-sharing-ports)
```
檔案和印表機共用所需的防火牆埠未開啟 (埠 445 和 139) 。
```