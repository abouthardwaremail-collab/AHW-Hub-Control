# Third-party components

## VirtualHere

The application uses a separately obtained VirtualHere USB filter/helper. Official source: https://www.virtualhere.com/node/4352

The helper and driver are not included in the original R11 package. They remain subject to the original vendor's terms. AboutHardware does not claim ownership of them or permission to redistribute them. A permission request was sent; approval has not been established. Private readback compatibility is restricted to the analyzed helper/driver versions. The application does not modify the driver or hub firmware.

## USB ID database

The embedded USB name snapshot was derived from the local systemd hardware database, which identifies linux-usb.org/usb.ids as its source. It contains 3,427 vendor and 20,528 product keys. See USB_DATABASE_NOTICE.txt in the original archive for attribution and full BSD notice. The original source date is unknown; review upstream notices before redistributing updated datasets.

Upstream: https://github.com/usbids/usbids and https://www.linux-usb.org/usb-ids.html

The original package's notice identifies GPL-2.0-or-later or BSD-3-Clause alternatives and uses the BSD option for the database. Those terms are separate from the application's MIT license.

RSHTECH, Realtek, VirtualHere and other marks belong to their respective owners. No affiliation or endorsement is implied.
