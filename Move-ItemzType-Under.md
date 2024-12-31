In OpenRose, ItemzType is acontainer for Itemz Breakdown structure. When we move ItemzType then system will also move all it's contained Itemz breakdown structure along with it.

### Move System ItemzType

Parking Lot ItemzType is a System ItemzType which is present in every Project within OpenRose.

In OpenRose, go to the project where ItemzType is present and make a note of it's ID along with Project's ID. 

![010 Move ItemzType Under](https://github.com/user-attachments/assets/f0b801d2-e729-4839-9492-9fca2b2bf6aa)

From the left side Navigation Bar, Select "Move - ItemzType Under" and then click on "Select Source ItemzType" button

![020 Move ItemzType Under](https://github.com/user-attachments/assets/2862e923-f56b-410c-a0bb-b271e6dba102)

Provide Id of the source ItemzType and click "Yes" Button. Verify that ItemzType details are selected. 

**NOTE: If the source ItemzType is "Parking Lot" then automatically Target Project will also be selected. This is because OpenRose application is designed to NOT allow Parking Lot ItemzType to be moved outside of it's project.**

![030 Move ItemzType Under](https://github.com/user-attachments/assets/8dc774b9-8ac4-4ba3-9552-88f638bf60d4)

Because, in this case, we want to move source ItemzType at the Top position under Project, let's select "At the Top of Child List" and click on "Move Source ItemzType Under Selected Target Project" button. 

![040 Move ItemzType Under](https://github.com/user-attachments/assets/388960b0-888b-439c-ae7e-d0b194e0825a)

Once ItemzType is successfully moved then following confirmation will appear. Click on "Ok" button.

![050 Move ItemzType Under](https://github.com/user-attachments/assets/fe9433ec-525b-41d1-bbc0-88c566561c29)

Now refresh your target Project and verify that source ItemzType has moved to it's desired location. 

![060 Move ItemzType Under](https://github.com/user-attachments/assets/3cecbf48-022f-43aa-abae-8bf3dd5872b7)

---

### Move Non-System ItemzType

In OpenRose, users can create desired custom ItemzType within a Project. Non-System ItemzType can be moved at different location within the Project and also to another Project within OpenRose repository.

Lets start by making a note of source ItemzType ID and target Project ID. In this senario, we will move Business Requirements ItemzType at the TOP position within it's current project.

![070 Move ItemzType Under](https://github.com/user-attachments/assets/8eadb5fa-6961-4033-a5a5-283c93eac224)

From the left side Navigation Bar, Select "Move - ItemzType Under" and then click on "Select Source ItemzType" button

![080 Move ItemzType Under - Copy](https://github.com/user-attachments/assets/fb2442e7-f056-49b3-975f-55bba2c35699)

Provide Id of the source ItemzType and click "Yes" Button. Verify that ItemzType details are selected. Click on "Select Target Project" button and select target Proejct from the drop down list  and click on "Yes" button.

![090 Move ItemzType Under - Copy](https://github.com/user-attachments/assets/b0bb9afb-125e-41ad-a931-43a1a9daf7be)

Verify that target Project details are now visible. Select "At the Top of Child List" option and click on "Move Source ItemzType Under Selected Target Project" button.

![100 Move ItemzType Under](https://github.com/user-attachments/assets/368cc938-f97a-4f4f-8495-10e2816d97fb)

Once ItemzType is successfully moved then following confirmation will appear. Click on "Ok" button.

![110 Move ItemzType Under](https://github.com/user-attachments/assets/ef01dc6f-dcab-47e3-a09a-27ca26603e70)

Now refresh your target Project and verify that source ItemzType has moved to it's desired location. 

![120 Move ItemzType Under](https://github.com/user-attachments/assets/e93e998f-c526-4ba1-9659-536cc4f0a103)

**NOTE: Following this same process, it's possible to move "Non-System OR Custom" ItemzType from one  Project to another within a single OpenRose repository.**

