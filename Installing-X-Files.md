# Installing X-Files

X-Files runs on **Xbox One** and **Xbox Series X|S** in Developer Mode. Installing takes
about 10 minutes the first time. You only need:

- Your Xbox console
- A computer, tablet, or phone on the same Wi-Fi network

## Step 1 — Enable Developer Mode

1. On your Xbox, open the **Microsoft Store** and install **Dev Home**.
2. Open Dev Home and select **Developer Mode**.
3. Confirm the switch — your Xbox will restart into Developer Mode.

Developer Mode is a separate environment: your normal games and apps still work, but you
switch between them when you restart your console.

## Step 2 — Download the app package

1. Open the [X-Files releases page](https://github.com/marcelofrau/x-files-uwp/releases).
2. Find the latest release and download the `.zip` file.
3. Extract the zip — inside you'll find the `.msix` package file.

## Step 3 — Open the Xbox Device Portal

The Device Portal is a web page that your Xbox runs. Open a browser on any device on your
network and go to:

```
https://<XBOX-IP>:11443
```

Replace `<XBOX-IP>` with your console's IP address (Dev Home shows it, or check your
router's device list). Accept the security warning — the connection is encrypted with a
self-signed certificate.

## Step 4 — Install the app

1. In the Device Portal, go to **Apps** → **Add**.
2. Select the `.msix` file you extracted.
3. Click **Install** and wait for it to finish.
4. On your Xbox, you'll find **X-Files** in **My games & apps** under Developer Mode.

## Updating

When a new release comes out, download the new package and repeat **Step 3** and
**Step 4**. Your files and settings are kept.

## Troubleshooting

- **Portal page won't open** — make sure your device is on the same network and the IP is
  correct.
- **Install fails with a certificate error** — the package and the console must trust the
  same developer certificate; try re-downloading the latest package.
- **App doesn't show up** — check you installed it while in Developer Mode, not the retail
  side of the console.
