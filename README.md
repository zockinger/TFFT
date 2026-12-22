<p align="center">
  <img src="images/zockinger-logo.gif" alt="Zockinger Technologies" width="337">
</p>

# TFFT – The Facilitator For TSM

**A command-line oriented user interface for the professional TSM administrator.**
For IBM Tivoli Storage Manager / IBM Spectrum Protect (TSM / ISP).

![TFFT screenshot](images/tfft-screenshot.png)

Are you using the TSM command line (`dsmadmc`) to administer your TSM servers?
Perhaps you are using two `dsmadmc` windows, one as a console and one to enter commands?
And perhaps you have a whole bunch of TSM servers to manage?

I had all of the above, and it resulted in having dozens of `dsmadmc` windows open all the time. That is why I wrote **T**he **F**acilitator **F**or **T**SM: now I can have lots of console sessions open without lots of windows cluttering up the desktop.

There is still a lot of work to do, but a number of TSM administrators (including myself) have been using TFFT for their daily work for years now.

## Features

- Real-time TSM console
- TSM macro and background job control
- Customizable alerts and message filters
- Support for multiple TSM servers (up to 90)
- Centralized main console
- User-defined functions

## Requirements

- Windows 7 or newer
- TSM / ISP servers V5.5, V6, V7.x and V8

## Troubleshooting

### SSL connections
From V1.15 on, TFFT uses an installed ISP Administrative Command Line for SSL connections.
Since V1.17, the old `dsmadmc` is included again for non-SSL connections and portable installations.

If you need to connect without SSL to a server that requires it, you can relax the security setting of your admin ID:

```
UPDATE ADMIN <adminid> SESSIONSECURITY=TRANSITIONAL
```

