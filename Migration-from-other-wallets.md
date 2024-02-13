# How to

Most likely, when you onboarded with another wallet you either used social auth, ledger, or mnemonic to derive your account. Please check out [the account types section](https://github.com/trilitech/umami-v2/wiki/Account-types) of the Wiki.

- For mnemonic, please use the "Import with Seed Phrase" section of the onboarding. Enter your mnemonic and make sure that the derivation path matches.

- For ledger, select the correct derivation path.

- For secret key accounts, paste your secret key.

- For social accounts, onboard with social auth.

# Examples

## Galleon
You have an option to export your `secret key`.

<details>
  <summary>1. Click on the "key" icon next to your account</summary>
<img width="435" alt="Screenshot 2024-02-04 at 14 29 03" src="https://github.com/trilitech/umami-v2/assets/129749432/1c9b70d4-11bf-46be-af89-efcfd9e835d0">
</details>

<details>
  <summary>2. Enter your wallet password at the bottom</summary>
<img width="645" alt="Screenshot 2024-02-04 at 14 29 13" src="https://github.com/trilitech/umami-v2/assets/129749432/d48efa10-2ecf-4e1a-9272-18c5022e1af5">
</details>

3. Click the "Show" button

4. Copy the secret key to the corresponding field in Umami

## Kukai

1. Simply onboard with the `social` account you use in Kukai 🙂 

## Temple

You can port your Temple account to either `seed phrase` or the `secret key` Umami account. Both will require you to set a password, but only the `seed phrase` will give you the option to derive more than 1 accounts out of the same seed phrase (mnemonic). 

The process is similar for both. We'll go through the mnemonic one:

<details>
  <summary>1. Open your wallet settings</summary>
<img width="315" alt="Screenshot 2024-02-04 at 14 35 18" src="https://github.com/trilitech/umami-v2/assets/129749432/73212511-ee6f-43d9-8367-2a09d4e11fe6">
</details>

<details>
  <summary>2. Click "Reveal Seed Phrase"</summary>
<img width="309" alt="Screenshot 2024-02-04 at 14 35 13" src="https://github.com/trilitech/umami-v2/assets/129749432/594ef048-da25-4b3c-bc05-a20c01c141da">
</details>

<details>
  <summary>3. Enter your password & click "Reveal"</summary>
<img width="586" alt="Screenshot 2024-02-04 at 14 35 05" src="https://github.com/trilitech/umami-v2/assets/129749432/3eca562a-49d4-4c70-9287-17fc60f233cf">
</details>

<details>
  <summary>4. Click on the seed phrase field to reveal it. Copy your seed phrase and derivation path.</summary>
<img width="459" alt="Screenshot 2024-02-04 at 14 36 59" src="https://github.com/trilitech/umami-v2/assets/129749432/1b405841-3463-4d31-b29b-4409345b42a5">
</details>

5. Open Umami, onboard with an existing wallet and click the "Import with Seed Phrase" button.

<details>
  <summary>6. Don't forget to select the correct amount of words in your mnemonic. Paste the mnemonic and proceed further.</summary>
<img width="536" alt="Screenshot 2024-02-04 at 14 39 14" src="https://github.com/trilitech/umami-v2/assets/129749432/d6624bc7-9397-488c-b5da-4a85e46c3014">
</details>

<details>
  <summary>6. On the derivation path step please select the one that was on the reveal seed phrase page in Temple. Replace the `<account_index>` with `?`.</summary>
<img width="459" alt="Screenshot 2024-02-04 at 14 36 59" src="https://github.com/trilitech/umami-v2/assets/129749432/6b3537e3-4710-4617-b9b5-18b2cf5700e3">
<img width="515" alt="Screenshot 2024-02-04 at 14 40 51" src="https://github.com/trilitech/umami-v2/assets/129749432/9951dbcd-3195-4822-80d2-497fdf4cc7e8">
</details>



