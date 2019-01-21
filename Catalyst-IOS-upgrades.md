# Pre-Upgrade Tasks

1. Save running-configuration to startup-configuration:
   > wr mem > 

2. Copy startup-configuration to TFTP server
   > copy flash://startup-config tftp://x.x.x.x/switch_name.config.txt >

3. Copy new firmware to flash
   > copy tftp://x.x.x.x/cat3k_caa-universalk9.16.03.07.SPA.bin flash:// >

4. Install new software:
   > software install file flash:cat3k_caa-universalk9.16.03.07.SPA.bin >

5. Reload stack.


Rename packages.conf.00 to packages.conf to roll back.

request platform software package install switch all file flash:{{ catos_image_file }} force auto-copy
request platform software package clean switch all