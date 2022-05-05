# /input

The `/input` endpoint can be used to send button presses to the Switch. This can be used as an easier alternative to sys-hid since you do not need to set up any socket connections yourself since this is done by `POST`-ing the key presses.

## Request
You request with form-data with the field `keys` so the the key code you want to be activated.

## Key Codes
Taken from [switchbrew/libnx](https://github.com/switchbrew/libnx/blob/master/nx/include/switch/services/hid.h#L256);

| Button            | Code to send |
|-------------------|--------------|
| A                 | 1 << 0       |
| B                 | 1 << 1       |
| X                 | 1 << 2       |
| Y                 | 1 << 3       |
| Left Stick        | 1 << 4       |
| Right Stick       | 1 << 5       |
| L                 | 1 << 6       |
| R                 | 1 << 7       |
| ZL                | 1 << 8       |
| ZR                | 1 << 9       |
| Plus              | 1 << 10      |
| Minus             | 1 << 11      |
| D-Pad Left        | 1 << 12      |
| D-Pad Up          | 1 << 13      |
| D-Pad Right       | 1 << 14      |
| D-Pad Down        | 1 << 15      |
| Left Stick Left   | 1 << 16      |
| Left Stick Up     | 1 << 17      |
| Left Stick Right  | 1 << 18      |
| Left Stick Down   | 1 << 19      |
| Right Stick Left  | 1 << 20      |
| Right Stick Up    | 1 << 21      |
| Right Stick Right | 1 << 22      |
| Right Stick Down  | 1 << 23      |
| SL Left           | 1 << 24      |
| SR Left           | 1 << 25      |
| SL Right          | 1 << 26      |
| SR Right          | 1 << 27      |
| Palma             | 1 << 28      |
| Verification      | 1 << 29      |

## Example
`curl -X POST -H 'Accept: */*' -H 'Accept-Encoding: gzip, deflate' -H 'Connection: keep-alive' -H 'Content-Type: application/x-www-form-urlencoded' -d keys=1 http://192.168.178.70:8080/input`