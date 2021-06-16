The audio files are stored in `/etc/ch` which are all in Mandarin. In a later version of the firmware the new audio files appeared (in folders   `en`, `es` and `ru`). There is also German, Italian and French in another partition `/customer/voice`.
Note: you need atleast FW1.0.9 to enable other languages. Use the Aquara app to update, or copy the files from another device.

### Fix No1
Execute the command `set_language en` to change the language to english.
Edit the language to English (en) in `/mnt/config/factory_config.ini` to retain after a factory reset.

### Fix No2
Using a symbolic link to point each file in `/etc/ch/en/` to the corresponding file in the parent directory is an easy way to change the language to english.