# DApps integration

You can connect various decentralized applications (dApps) to your Umami wallet. 

This allows you to access decentralized services and applications directly from within your wallet app without switching between multiple platforms.

#### Caution! Umami cannot verify dApps you're using!
- use only the trustworthy dApps
- always check what you are signing
- make sure you check the request payload

<details>
  <summary>Example of request payload</summary>
  <img width="500" alt="Screenshot 2024-01-31 at 13 39 44" src="https://github.com/trilitech/umami-v2/assets/129749432/fe0abca8-37c6-4ccf-9cf1-8552821990b3">
</details>


## How can I connect my wallet to a dApp?
Umami uses [Beacon](https://www.walletbeacon.io/) to communicate with other dApps.

There are two ways to sync through it. We'll use [objkt.com](https://objkt.com/) for the demo.

### Connect using a deeplink
That's the simplest way

<details>
  <summary>1. Open dApp web page and click on the login icon</summary>
<img width="1729" alt="Screenshot 2024-01-31 at 13 17 51" src="https://github.com/trilitech/umami-v2/assets/129749432/0a97703a-8fe0-4926-920f-8c4f70133923">
</details>

<details>
  <summary>2. It will open the beacon connect modal window. If it does not have Umami listed yet, click on "Show more" for more options</summary>
<img width="900" alt="Screenshot 2024-01-31 at 13 17 55" src="https://github.com/trilitech/umami-v2/assets/129749432/d01f2194-6d73-47da-a6b8-dcfbac062661">
</details>

<details>
  <summary>3. Click on the Umami icon</summary>
<img width="582" alt="Screenshot 2024-01-31 at 13 18 05 2" src="https://github.com/trilitech/umami-v2/assets/129749432/16f02399-4671-4d54-8375-813b4d00f944"> 
</details>

<details>
  <summary>4. Now click the "Open desktop icon" button </summary>
<img width="523" alt="Screenshot 2024-01-31 at 13 32 43" src="https://github.com/trilitech/umami-v2/assets/129749432/81f2ee05-8411-49f6-9c4f-182a3adbd843">
</details>

<details>
  <summary>5. It will open a separate tab in your browser asking whether it can open the app. Click the "Open Umami" button</summary>
<img width="593" alt="Screenshot 2024-01-31 at 13 32 51" src="https://github.com/trilitech/umami-v2/assets/129749432/fafbc419-a4a4-49f2-9d8c-af9d94f3c44e">
</details>

<details>
  <summary>6. After that, you'll see the permission request modal, fill the form in with all the required data and click the "Grant" button</summary>
<img width="534" alt="Screenshot 2024-01-31 at 13 20 39" src="https://github.com/trilitech/umami-v2/assets/129749432/e3c73432-bc25-45a3-bf83-0024e6dc9d4a">
</details>

<details>
  <summary>7. Sign a payload to verify you're the account holder</summary>
<img width="491" alt="Screenshot 2024-01-31 at 13 40 57" src="https://github.com/trilitech/umami-v2/assets/129749432/dd7feeb2-7e7b-4607-a5e6-9efe2aeb3a0a">
</details>

### Connect with QR Code
<details>
  <summary>1. Open dApp web page and click on the login icon</summary>
<img width="1729" alt="Screenshot 2024-01-31 at 13 17 51" src="https://github.com/trilitech/umami-v2/assets/129749432/0a97703a-8fe0-4926-920f-8c4f70133923">
</details>

<details>
  <summary>2. It will open the beacon connect modal window. Click on "Show more" for more options</summary>
<img width="900" alt="Screenshot 2024-01-31 at 13 17 55" src="https://github.com/trilitech/umami-v2/assets/129749432/d01f2194-6d73-47da-a6b8-dcfbac062661">
</details>

<details>
  <summary>3. Click the "Show QR" button</summary>
<img width="582" alt="Screenshot 2024-01-31 at 13 18 05" src="https://github.com/trilitech/umami-v2/assets/129749432/b9f42a3c-9ec8-4c52-b67b-06babf008cc4">
</details>

<details>
  <summary>4. Click the "Beacon" button</summary>
<img width="565" alt="Screenshot 2024-01-31 at 13 20 26" src="https://github.com/trilitech/umami-v2/assets/129749432/7f1448b2-e78c-4812-a20c-d6c71ad34a89">
</details>

5. Click on the QR to copy it

<details>
  <summary>6. Open Umami app, go to the "Settings page", click on the "dApps" menu item, and then click the "Paste a peer request code" button
</summary>
<img width="1270" alt="Screenshot 2024-01-31 at 13 20 05" src="https://github.com/trilitech/umami-v2/assets/129749432/f868e27f-5c48-4bb3-a3e6-4932c7640dcf">
</details>

<details>
  <summary>7. After that, you'll see the permission request modal, fill the form with all the required data and click the "Grant" button </summary>
<img width="534" alt="Screenshot 2024-01-31 at 13 20 39" src="https://github.com/trilitech/umami-v2/assets/129749432/e3c73432-bc25-45a3-bf83-0024e6dc9d4a">
</details>

<details>
  <summary>8. Sign a payload to verify you're the account holder</summary>
<img width="491" alt="Screenshot 2024-01-31 at 13 40 57" src="https://github.com/trilitech/umami-v2/assets/129749432/dd7feeb2-7e7b-4607-a5e6-9efe2aeb3a0a">
</details>


## Troubleshooting
If something goes wrong during the connection, there is no need to worry.

To start the process again you can:
- remove dApp connection
- restart the app
- refresh the dApp web page

For instance, if you accidentally closed the permission request modal, but the dApp is listed in the dApps drawer, simply click the "Trash" button next to the dApp connection and start the process again
 


