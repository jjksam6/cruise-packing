# Cruise Packing Checklist

Shared, editable cruise packing checklist for Michael and Jen.

**Live site:** https://jjksam6.github.io/cruise-packing/

The list comes from the Apple Numbers packing spreadsheet. It is organized by Family, Michael, Jennifer, Jayden, Sam, Kristen and Kids, and grouped by category.

## Files

- `index.html`: the checklist page (plain HTML/JS, no build step).
- `data.json`: the shared list. Every check, add, remove or reset made on the site is saved here as a commit.

## Using the site

- **Who** drop-down (or the progress pills) switches between All, Family, Michael, Jennifer, Jayden, Sam, Kristen and Kids, and shows packed / total progress for each.
- **All / To pack / Packed** filters which items are shown.
- Tap an item's checkbox to mark it packed or unpacked.
- **＋ Add item** adds a forgotten item: name, who, category (pick an existing one or type a new one), qty and notes.
- **✕** next to an item removes it (asks first).
- **Reset all to unpacked** clears every checkmark (asks first).

Changes are shared: the page reloads the list every 30 seconds and whenever you come back to the tab, so Michael and Jen see each other's changes. Rapid taps are saved together after about 1.5 seconds.

## Turning on editing (once per device)

Without a token the site is view only. To edit, each device needs a GitHub fine-grained personal access token that can write to this repo:

1. Sign in to GitHub as `jjksam6` and open https://github.com/settings/personal-access-tokens/new
2. Token name: `Packing checklist`. Expiration: choose a length (for example 1 year, or Custom).
3. Repository access: **Only select repositories**, then select **cruise-packing**.
4. Permissions → Repository permissions → **Contents**: **Read and write**. Leave everything else as is.
5. Click **Generate token** and copy the token (it starts with `github_pat_`).
6. On the site, tap the ⚙️ Settings button, paste the token, and tap **Save & test**.

The token is stored only in that browser's localStorage. It is never written to this repo.

Jen can paste the same token on her phone, or be added as a collaborator (repo **Settings → Collaborators**) and make her own token with the same settings.

If the token expires or is deleted, the site goes back to view only until a new one is saved.

## How saving works

The page reads `data.json` through the GitHub contents API (`GET /repos/jjksam6/cruise-packing/contents/data.json`) and saves with a `PUT` to the same endpoint using the file's current `sha`. If someone else saved in between (HTTP 409/422), it fetches the latest file, reapplies the change on top, and tries again, so simultaneous edits are not lost.
