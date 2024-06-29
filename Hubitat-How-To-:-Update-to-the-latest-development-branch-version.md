

Usually, there are two versions maintained for each of my drivers : 
* a production version (presumably stable), which is available for an update via HPM.
* developments branch version - includes support for new devices, but also some changes in the common code (libraries) shared with other drivers. 

As I don't have all the devices supported by this and the other drivers, it is not possible to fully test everything. So that's why the dev .branch versions exist - if no one complains that something has got broken in the latest versions, I usually merge the same code changes in the main version a week or two later, and then increase the HPM manifest version, which pushes a notification that there is driver version update for all users.

The easiest way to update the driver to the latest developments branch version is :
1. Click on ''Drivers Code" 
2. Filter the list of the drivers shown (type 'mmWave' as an example)
3. Click on the driver name (because some drivers are big in size, it may take a while, until the driver code window opens)
![d2a96694bbcb59de4cc746598d5001c96e0d7aef](https://github.com/kkossev/Hubitat/assets/6189950/69e6e12a-2252-4c1a-b52b-5a756975bfda)

4. Click on the Import button on the top right corner.
The correct URL of the dev. branch code should be already filled in automatically.
5.Click again on the Import button within the popup window

![23f70ca22a4452ae5d91e74cd946156d2e4bf4e6](https://github.com/kkossev/Hubitat/assets/6189950/3f96d63b-d37f-45c3-b93a-eac5ccfaee21)

6. Confirm the driver code overriding.

![изображение](https://github.com/kkossev/Hubitat/assets/6189950/5883012b-ba85-447b-bccb-1912d77ba85b)

7. Click on the Save button
![изображение](https://github.com/kkossev/Hubitat/assets/6189950/986fce99-e8a7-4b72-8009-4fcb1a33abcd)



---------------

back to [How To](https://github.com/kkossev/Hubitat/wiki/How%E2%80%90To#-how-to-update-to-the-latest-development-branch-version) 

back to [Wiki Home](https://github.com/kkossev/Hubitat/wiki) 