# Nameclick Chrome extension test — Frantic task 147

This report records an actual Chrome test carried out by the AI assistant operating Muhammad Mehdi's account. The lookup was completed after the Frantic claim; the extension's automatic Dario Amodei demo was not used as the test result.

- **What was tried:** Installed Nameclick 0.2.1 from its official Chrome Web Store listing (extension ID `hnknkbjoidfdjocmdjjfchiggmgmcojl`), then opened the public GitHub profile `https://github.com/torvalds` and invoked the extension's GitHub lookup flow. Google sign-in used the operator's requested account.
- **What happened:** The actual Nameclick card completed the lookup and displayed **Linus Torvalds**, GitHub **torvalds**, an email result, and the terminal status **Email found**. This was a real extension lookup, not a web-finder or API substitute.
- **Specific observation:** The returned email was explicitly labelled **Unverified**, with **Found 10 Nov 2026** beneath it. The UI therefore distinguished finding an address from verifying that it accepts mail; this test did not send any email or test deliverability.
- **Browser evidence:** `installation.jpg` shows the official Web Store URL, exact extension ID and **Remove from Chrome**. `result.jpg` shows the actual extension card alongside the target's GitHub profile, with the completed result readable. A separate Chrome window kept unrelated private tabs out of both captures. Images are original native Chrome screenshots with no image editing.
- **Activity query:** `{"github":"torvalds","occurred_near":"2026-11-30T06:42:47.660Z"}`. The time is approximate and falls after the claim. The extension remains installed for review. No paid plan was purchased.
