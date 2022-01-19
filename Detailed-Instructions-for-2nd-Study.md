# Instructions for Data Collection

The 2nd study will feature a change from the 1st in that the angle of the lamp is to be detected in addition to the timestamp of the touch event.

Procedure:

1. Put in batteries and immediately affix the 4 devices to the back of 4 lamps. We are not collecting illumination data as the room lights in the clinic stay on all the time. The Clinic does not want the devices affixed to the front of the lamps. Therefore illumination data of the lamp itself will not be taken either.

Note the exact day and time and serial number of each device along with the location of the lamp (eg. exam room 1). This serial number is written on the devices.

2. Next it is important to clear the log initially. Comment out lines 64-65 of the bletest.py python script so the script does not try to collect data:

            #print everything in the log
            #for i in range(int(log_size[2:])):
            #    t.hb_ble_command('A/AO/O',device)

Attached a BLED112 dongle to your computer and run the script in the presence of the devices.

3. Give each device an initial touch to kick off the log. The devices will reboot and the timestamp will be set to 0.  Note down this time.  un-comment the lines in the python script so it is back the way it was before.

4. After 7 days, visit the clinic again and run the python script. This will collect all of the data in the terminal window.  Be patient...it may take several minutes to download all the data from all 4 devices.

Copy all of the terminal window data into a spreadsheet. 

When the script is done, the devices will reboot the next time they are touched.  Touch all of the devices.  Note down the time... the logs will start over again at timestamp 0.

5. Repeat for 3 more visits until the devices have been in the clinic for 4 full weeks of dental practice.   After 4 weeks, the batteries might be getting low on the devices.



# Processing the Data

The data will be in a csv format with 2 header rows for each device such as the example below:

60:C0:BF:10:2F:FD
A/813,393229,750
A/1,70,0

The first line is the serial number of the device
Ignore the "A/".
The 2nd line has 3 bits of header information.... '813' is the size of the log, '393229' is the current timestamp, and '750' is unused.
Each data row that follows is..... '1' is the log entry number, '70' is the timestamp of the touch event, '0' is the angle of inclination from horizontal.

Correlate timestamp 0 with the time you noted in step 3 when the log was initially cleared and the devices rebooted.

For each datapoint:
Datetime =<initial datetime>+<raw timestamp in data>/24/3600/2    <----- Note the timestamp is in units of half seconds, hence dividing by 2.

Lastly, it may be beneficial to 'cluster' the data in order to record true 'touch events'.... it seems that a 'touch' usually has a duration of a few seconds as the dentists spends time adjusting the lamp to the right position.  One method of clustering is to only record the last 'touch' in a series of touches if they are spaced less than one timestamp apart.   This can be accomplished in excel:

=IF(B444>(B443+1),B443,)

Where B443 is a touch timestamp, and B444 is the next touch timestamp.  This formula keeps the timestamp only if the previous timestamp was more than 0.5 seconds in the past.








