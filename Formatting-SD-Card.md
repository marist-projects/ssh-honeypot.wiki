Depending on how you formatted your SD card, it might not take up the whole card. An easy fix is as follows:

- [ ] Resize SD card 
	- [ ] fdisk -uc /dev/mmcblk0
	- [ ] Type "d" for delete
	- [ ] Type "2" for the partition
	- [ ] Type "n" for new partition
	- [ ] Type "p" for primary
	- [ ] Type "2" for partition
	- [ ] Type where ever the last partition left off, in my case it is 125056
	- [ ] Hit "enter" for default which is the max of the SD card
	- [ ] Type "w" for writing the changes
	- [ ] Reboot
	- [ ] resize2fs /dev/mmcblk0p2