# Recover from deleted EFI partition
    # use win10/11 media creation tool to make USB
    # Boot from it | select recover this PC
    # Troubleshoot --> CMD prompt

    # disk editing util
    diskpart

    # lists all storage devices
    list disk

    # select disk that win install on
    select disk whatever number
    
    # confirm EFI missing
    list part

    # create EFI partition
    create part efi size=1024

    # format created partition
    format fs=fat32 quick

    # Give it a letter
    assign letter=M

    # exit diskpart

    # Changes to proper partition for boot files
    type C:
    then X:
    
    # Makes boot files
    bcdboot C:\windows /s M: /f uefi