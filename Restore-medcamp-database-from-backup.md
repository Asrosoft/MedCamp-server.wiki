### Pre-requisites:
- USB stick to transfer backup file between machines

### Process
- locate most recent .gz file in one of the network's laptops Downloads folder and copy to USB stick
- on any client laptop connected to the medcamp network, insert the USB stick
- click Close in the top right of the medcamp application page to show the Turnkey Linux control panel
- Click the Adminer icon
- Enter the username medcamp and password medcamp
- In the left side of the page, select medcamp from the drop down list labelled DB:
- Click Import, just below the DB: box
- Click the Browse... button in the File Upload section
- In the file open window, locate and select the .gz file copied on the USB stick
- Click the Execute button
- Note that it can take several minutes to complete the restore, depending on the size of the database.
- Be patient. DO NOT LEAVE THE PAGE. If you do so, the restore will be incomplete.
- when the restore is complete, it will show the number of queries executed:
![](https://raw.githubusercontent.com/Asrosoft/MedCamp-server/master/assets/restore-complete.png)