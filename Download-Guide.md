# <a id="download-guide"></a>Download Guide

You can obtain datasets in three main ways:

## <a id="option-1-direct-download-doj"></a>Option 1 — Direct Download (DOJ)

Each dataset includes an official DOJ `.zip` URL.

Example:

```text
https://www.justice.gov/epstein/files/DataSet%2012.zip
```

These links may be slow, rate-limited, or occasionally cut off (as seen with Data Set 9).

---

## <a id="option-2-torrent-magnet-links-recommended"></a>Option 2 — Torrent Magnet Links (Recommended)

Torrent magnets are the most reliable way to:

* avoid server throttling
* resume partial downloads
* preserve long-term availability

A magnet link looks like this:

```text
magnet:?xt=urn:btih:....
```

---

## <a id="option-3-internet-archive-mirrors"></a>Option 3 — Internet Archive Mirrors

Where possible, datasets are also mirrored to archive.org.

These are helpful if you:

* can’t use BitTorrent
* need a simple HTTP resume
* want a third preservation layer

---

# <a id="how-to-torrent-the-magnet-links"></a>How to Torrent the Magnet Links

## <a id="step-1-install-a-torrent-client"></a>Step 1 — Install a Torrent Client

You need a BitTorrent client that supports magnet links.

Recommended:

* **qBittorrent (Windows/Linux/macOS)**
  [https://www.qbittorrent.org/](https://www.qbittorrent.org/)

* **Transmission (macOS/Linux)**
  [https://transmissionbt.com/](https://transmissionbt.com/)

---

## <a id="step-2-copy-the-magnet-link"></a>Step 2 — Copy the Magnet Link

In this repo, magnets are provided in copy-safe blocks:

```text
magnet:?xt=urn:btih:....
```

Highlight the entire line and copy it.

---

## <a id="step-3-add-the-magnet-to-your-client"></a>Step 3 — Add the Magnet to Your Client

In qBittorrent:

1. Open qBittorrent
2. Click **File → Add Torrent Link**
3. Paste the magnet URI
4. Click **Download**

In Transmission:

1. Open Transmission
2. Click **Open URL**
3. Paste the magnet link
4. Confirm

---

## <a id="step-4-let-it-complete-verify-size"></a>Step 4 — Let It Complete + Verify Size

Some datasets are very large (10 - 80+ GB).

Make sure the completed size matches the dataset label.

Example:

* Data Set 10 ≈ 82 GB
* Data Set 11 ≈ 27.5 GB
* Data Set 9 = >181.3 GB (historically incomplete)

---

## <a id="step-5-please-seed-after-downloading"></a>Step 5 — Please Seed After Downloading

Torrent preservation only works if people continue seeding.

After completion:

* leave your torrent client running
* seed back to others
* help keep the archive alive

---

# <a id="hash-verification"></a>Hash Verification

Some datasets include SHA1 / SHA256 / MD5 hashes.

Example:

```text
SHA256: ...
```

Linux/macOS:

```bash
sha256sum DataSet_10.zip
```

Windows PowerShell:

```powershell
CertUtil -hashfile DataSet_10.zip SHA256
```

Compare output to the expected hash value.
