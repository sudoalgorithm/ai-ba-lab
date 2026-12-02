# Data rules for this lab

A short training summary. Your project's contract and your company's policy always come first.

| Class | What it is | AI use |
| --- | --- | --- |
| 🟢 Green | Public, internal or synthetic material, such as everything in this lab | Allowed |
| 🟡 Amber | Client material without personal data, where the contract and client allow processing outside the country | Mask with Presidio, review every line, approved tools only |
| 🔴 Red | Customer records, national IDs, production data, credentials, classified data, or anything that must stay in-country | **No cloud AI, even after masking** |

Not sure? Take the higher class and ask your delivery manager.

**Presidio is a first pass.** It misses first names, some emails and most Arabic text. It doesn't recognise confidential content such as prices or designs, and it doesn't stop an AI assistant reading other files in the open folder. Keep unmasked originals **outside** the folder you open in VS Code.

Sent unmasked personal data to an AI tool by mistake? Tell your delivery manager the same day.
