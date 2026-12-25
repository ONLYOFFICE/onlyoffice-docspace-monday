# ONLYOFFICE app for monday

Edit and collaborate on office files directly within your [monday](https://monday.com/) boards — powered by [ONLYOFFICE](https://www.onlyoffice.com/rooms).

This integration bridges your monday workflows with the secure collaborative environment, so teams can manage files, share rooms, and co-edit content without switching platforms.

## 🌟 Top features

### 🔗 Seamless document integration

Link office files from your monday.com boards directly to [ONLYOFFICE rooms](https://www.onlyoffice.com/rooms). Keep every document tied to its task — no extra tabs, no scattered files.

### 👥 Real-time collaboration

Edit, co-author, and comment on files simultaneously with your team. All changes appear instantly.

### 🔐 Role-based access control

Assign roles like **Content Creator**, **Viewer**, or **Guest** to manage who can view or edit files.

### 🧩 Flexible workspace availability

Enable the app across **all monday workspaces** or select specific ones — perfect for teams with distinct projects or departments.

### ⚙️ Simplified admin setup

Admins can connect monday.com with ONLYOFFICE in minutes. Just provide the address, credentials, and SDK access — everything else syncs automatically.

### 🧱 Document privacy & secure sharing

Share files safely using **Public Rooms** or restricted **external links**. Collaborate securely while keeping full control over who can access or modify documents.

## ⚙️ Let's get you set up

1. **Install the app**
   - The monday admin installs the ONLYOFFICE app via the [monday.com Marketplace](https://monday.com/marketplace/listing/10000860/onlyoffice-docspace).
   - Choose its availability: either all Workspaces or specific ones.
   - You can change this later under **Manage Apps**.
   - Only admins can uninstall the app.
   <p align="left"
     <a href="https://www.onlyoffice.com/monday">
       <img width="400" src="https://static-site.onlyoffice.com/public/images/templates/office-for-monday/settings/img-mp.svg" alt="ONLYOFFICE DocSpace for monday.com">
     </a>
   </p>

2. **Connect to your ONLYOFFICE**
   - Go to your monday workspace where the app is installed.
   - Open a board → click the plus icon → find **ONLYOFFICE** under **Apps**.
   - An app tab appears. There, enter your:
     - ONLYOFFICE address
     - Login
     - Password
   - If you don't have an account, [create one for free here](https://www.onlyoffice.com/signup).
   <p align="left"
     <a href="https://www.onlyoffice.com/monday">
       <img width="400" src="https://static-site.onlyoffice.com/public/images/templates/office-for-monday/settings/img-ds.svg" alt="ONLYOFFICE DocSpace for monday.com">
     </a>
   </p>

3. **Enable SDK access**
   - In your **ONLYOFFICE**, navigate to
     `Developer Tools → Embed SDK`.
   - Add both your **monday.com URL** and `https://integration.onlyoffice.com` under
     *Add the allowed domains for this workspace*.
   <p align="left"
     <a href="https://www.onlyoffice.com/monday">
       <img width="400" src="https://static-site.onlyoffice.com/public/images/templates/office-for-monday/settings/img-js.svg" alt="ONLYOFFICE DocSpace for monday.com">
     </a>
   </p>

4. **Authorize**
   - After successful login, you'll see:
     *Welcome to ONLYOFFICE Board!* → *You have successfully logged in*.
   - Other monday users can use the app once the admin completes setup.

Once the admin sets up the link, everyone on your board can start creating and editing files right away.

## Ready? Let's create your first room

Once the app is configured, the monday admin can start linking boards to the rooms.

Click **Create Room** in the app tab. This automatically creates a **Public Room** in ONLYOFFICE with two tags:

- `monday integration`
- `monday board - <board_id>`

This public room acts as a shared collaboration hub for all team files related to that board. Within this room, team members can store, edit, and collaborate on office documents, including text docs, presentations, PDFs, and spreadsheets.

<p align="center">
  <a href="https://www.onlyoffice.com/monday">
    <img width="600" src="https://static-blog.onlyoffice.com/wp-content/uploads/2025/07/14160426/DocSpace-room-in-monday.png" alt="ONLYOFFICE DocSpace for monday.com">
  </a>
</p>

## 👥 Access & permissions - who gets what access

Admins, content creators, and viewers each have specific rights — making it easy to control who edits and who views.

- The room is created **on behalf of the ONLYOFFICE admin**.
- All **Team Members** from monday are added to the room as **Content Creator**.
- **Viewers** and **Guests** are not added automatically, but can still open files from the room using an external link (read-only access).
- Even if the board is shared with a wider group (e.g., “Everyone at Project X”), these users won't be invited to the room but can access files for viewing.

<p align="center">
  <a href="https://www.onlyoffice.com/monday">
    <img width="600" src="https://static-site.onlyoffice.com/public/images/templates/office-for-monday/usage/access.svg" alt="ONLYOFFICE DocSpace for monday.com">
  </a>
</p>

## Managing linked rooms

Here's how to clean up or reconnect your monday.com boards without losing your documents.

### When you delete or archive a room

If you delete or archive the room linked to a monday board:
- Click **Unlink Room** in the app tab.
- This disconnects the old room from the board.
- You can then create a **new room** for the same board.

<p align="center">
  <a href="https://www.onlyoffice.com/monday">
    <img width="600" src="https://static-site.onlyoffice.com/public/images/templates/office-for-monday/should-know/deleted.svg" alt="ONLYOFFICE DocSpace for monday.com">
  </a>
</p>

### When you uninstall the app

Uninstalling the app resets its connection to your ONLYOFFICE and unlinks your boards from their rooms. If you install the app again, you will need to connect it to your ONLYOFFICE again.

### If your role is Viewer or Guest

Even if you're a **Viewer** or **Guest** on monday, you can still log in with an existing ONLYOFFICE account:
1. Click the ⚙️ **Gear icon** in the app tab.
2. Select **Go to App Settings** in the right-side panel.
3. In the pop-up, enter your **ONLYOFFICE login and password**.

This ensures everyone can access shared rooms according to their permissions.

<p align="center">
  <a href="https://www.onlyoffice.com/monday">
    <img width="600" src="https://static-site.onlyoffice.com/public/images/templates/office-for-monday/should-know/viewer.svg" alt="ONLYOFFICE DocSpace for monday.com">
  </a>
</p>

## 🔒 Security & authentication

- All connections between monday.com and ONLYOFFICE use secure HTTPS APIs.
- User credentials are stored via monday's secure token system — the app does not expose login details.
- ONLYOFFICE links and embedded sessions follow the same authentication protocols as your organization's ONLYOFFICE.
- Admins retain full control over linked room visibility and unlinking.

## 💡 Need help or have an idea?

* **✨ Want to know more?** Check out our [website](https://www.onlyoffice.com/monday) and [YouTube](https://youtu.be/vAGlfMb-jJA) for more info.
* **🐞 Found a bug?** Please report it by creating an [issue](https://github.com/ONLYOFFICE/onlyoffice-docspace-monday/issues).
* **👨‍💻 Need help for developers?** Check our [API documentation](https://api.onlyoffice.com).
* **❓ Have a question?** Ask our community and developers on the [ONLYOFFICE Forum](https://community.onlyoffice.com/).

---
<p align="center">
  Made with ❤️ by the <a href="https://www.onlyoffice.com/">ONLYOFFICE Team</a>
</p>