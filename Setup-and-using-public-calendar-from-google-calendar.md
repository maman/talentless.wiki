## Setup

To create public calendar, first click "Add other Calendar" button on the sidebar, then select "Create new calendar":

<img width="255" alt="image" src="https://github.com/user-attachments/assets/35024dd2-3981-46f8-9869-a35d3d3a2f43" />
<img width="386" alt="image" src="https://github.com/user-attachments/assets/e3e24025-a103-41c2-8a78-ffe062847167" />

Insert name and description, and make sure that you set the correct timezone. In my case, it's `Asia/Jakarta`

<img width="380" alt="image" src="https://github.com/user-attachments/assets/11829c30-d07d-40d8-9c91-18d95a2ffe1a" />

The newly created calendar will appear on the sidebar. Click it, and scroll to the bottom of the page. You'll find entry named "Secret Address in iCal format"

<img width="1059" alt="image" src="https://github.com/user-attachments/assets/912a0101-04f6-485a-a6c5-af7a7d38fdce" />

Copy the value, and use it for "TALENTLESS_PERSONAL_CALENDAR_LINK" secret.

## Using The personal calendar

Talentless works by checking whether there's any entry on your calendar that spans a day or more. If that's the case, it'll skip clocking in/out.