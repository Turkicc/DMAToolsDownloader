# DMAToolsDownloader

Downloads tools that are used to catch DMAs into C:\DMA Forensics.

## Usage

Open PowerShell as Administrator and run:

```powershell
powershell -ExecutionPolicy Bypass -Command "Invoke-Expression (Invoke-RestMethod 'https://raw.githubusercontent.com/Turkicc/DMAToolsDownloader/main/DMATOOLS.ps1')"
```

> Note: the DMA tools themselves are currently private, so the downloads will fail until they are made public
