### Move ItemzType Between

In OpenRose, identify and make a note of Source ItemzType ID and the target ItemzTypes ID.

![010 Move ItemzType Between](https://github.com/user-attachments/assets/36aaaae5-b2ce-44c1-a2e9-d2b66e661e72)

From the left side Navigation Bar, Select "Move - ItemzType Between" and then click on "Select Source ItemzType" button

![020 Move ItemzType Between](https://github.com/user-attachments/assets/ec14eea0-bc6a-45d8-b2c2-4440a84c647b)

Provide Id of the source ItemzType and click on "Yes" button. Now you should be able to see details of your source ItemzType. Click on "Select Target First ItemzType"  button.

![030 Move ItemzType Between](https://github.com/user-attachments/assets/166f7add-70df-4f5c-8257-a4a65f651bc9)

Provide Id of the First ItemzType ID and click on "Yes" button. Now you should see First ItemzType and it's immediate sibling Second ItemzType details. This way, we identify location to move source ItemzType Between First and Second ItemzType. Click on "Move Source ItemzType Between Selected Target Sibling 1st and 2nd ItemzType" button. 

![040 Move ItemzType Between](https://github.com/user-attachments/assets/aec0a39f-b96b-412d-97a6-3ce4e331d283)

On successful completion of source ItemzType move between 1st and 2nd Target ItemzType there will be a confirmation dialog box as per below. Click on "Ok" button.

![050 Move ItemzType Between](https://github.com/user-attachments/assets/9f237209-1fe2-496d-b5d0-192dffad93eb)

Refresh your OpenRose target Project and verify that source ItemzType has moved successfully between 1st and 2nd ItemzType along with all it's contained Itemz Breakdown Structure. 

![060 Move ItemzType Between](https://github.com/user-attachments/assets/1bd72118-c5e7-4734-9196-c97deb9024a1)

**NOTE: One can also move Parking Lot ItemzType (i.e. System ItemzType) between target 1st and 2nd ItemzType but within the same project. In OpenRose, "Parking Lot ItemzType" can not be moved outside of it's Project.**

If user tries to move Parking Lot ItemzType outside of it's project using Move ItemzType Between option then following error will pop-up. 

![070 Move ItemzType Between](https://github.com/user-attachments/assets/34628289-bf43-4448-a4d5-fcd92d1eebdd)

**Note: If user provides target 1st ItemzType ID which does not have immediate sibling 2nd ItemzType then you will see following error message.** 

![080 Move ItemzType Between](https://github.com/user-attachments/assets/a72b8838-137b-48cb-ad6f-fd815dd3908c)


