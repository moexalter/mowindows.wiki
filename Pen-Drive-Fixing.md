if pen drive is showing less space or pen drive totally not working
1. insert pen drive in usb slot
2. command prompt - windows key + r
3. type diskpart
4. type list disk (till will list your hard disk and pen drive, based on the size you will know which is pen drive)
5. type select disk 2 (disk 1 will be your hard disk)
6. type clean (you will see msg diskpart suceed in clean the disk, all data will be gone)
7. type create partition primary (diskpart succeed in creating the specified partition)
8. you may get a windows message to formate the pen drive, so do
9. remove pen drive, insert again , it will work
