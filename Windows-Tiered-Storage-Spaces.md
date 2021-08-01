# Creating a tiered storage space

See [here](https://github.com/freemansoft/win10-storage-spaces/blob/master/new-storage-space.ps1) and [here](https://mh1.photography/microsoft-tiered-storage-spaces/).

# Adding a disk to a tier and resizing it
Friendly names used below are the ones being used in the first setup guide linked above.

**WARNING: This will delete all data on the disk you add!**

### 0. Check prerequisites
```powershell
Get-PhysicalDisk | ft friendlyname,canpool,cannotpoolreason,size
```

If the "cannot pool reason" is insufficient capacity:
```powershell
diskpart
list disk
select disk <NUMBER>
detail disk # verify that you selected the correct disk
online disk
clean disk
offline disk
exit
Reset-PhysicalDisk -FriendlyName "<DISK NAME>"
```



### 1. Add disk to storage pool
```powershell
$PDToAdd = Get-PhysicalDisk -FriendlyName "<DISK NAME>"
Add-PhysicalDisk -PhysicalDisks $PDToAdd -StoragePoolFriendlyName "Storage Pool"
```
If you get an "Unsupported error"

```powershell
Reset-PhysicalDisk -FriendlyName "<DISK NAME>"
```

### 2. Only for HDDs: Set the media type
```powershell
Get-StoragePool -FriendlyName "Storage Pool" | Get-PhysicalDisk | ? MediaType -eq "Unspecified" | Set-PhysicalDisk -MediaType HDD 
```

### 3. Resize tiers
`<SIZE>` is something like 1500GB.
You can get the available space e.g. from the "Storage Spaces" section of the Windows control panel.
If you get an "Not supported" error, reduce the size by a few GB and try again.
```powershell
Get-StorageTier "Tiered VirtualDisk-SSDTier" | Resize-StorageTier -Size <SIZE SSD>
Get-StorageTier "Tiered VirtualDisk-HDDTier" | Resize-StorageTier -Size <SIZE HDD>
```

### 4. Resize volume in diskpart or volume manager (GUI)

# Optimize performance
Show performance infos:
```powershell
Optimize-Volume -DriveLetter <Drive Letter> -Analyze -Verbose
```
Defrag, Trim, Slab consolidation, Tier optimization
```powershell
Optimize-Volume -DriveLetter <Drive Letter> -Defrag -Verbose -NormalPriority
Optimize-Volume -DriveLetter <Drive Letter> -ReTrim -Verbose -NormalPriority
Optimize-Volume -DriveLetter <Drive Letter> -SlabConsolidate -Verbose -NormalPriority
Optimize-Volume -DriveLetter <Drive Letter> -TierOptimize -Verbose -NormalPriority
```