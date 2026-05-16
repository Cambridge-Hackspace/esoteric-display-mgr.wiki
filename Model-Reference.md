The following are models that you're most likely to interact with on the dashboard.

# Major Models

## Users

Users interact with the system in one way or another, either through the dashboard or through an API.
Users can be assigned to one or more Roles, and it is through this that they acquire Permissions.

## Roles

Roles are collections of Permissions.

## Permissions

Permissions are tags that grant access to various parts of the application. Valid permissions
are as follows:
| Permission         | Description                                                                                                             |
|:-------------------|-------------------------------------------------------------------------------------------------------------------------|
| users:manage       | Allows for the creation, deletion, and modification of users; users with this perm can only grant roles that they have. |
| roles:manage       | Allows for the creation, deletion, and modification of roles.                                                           |
| displays:manage    | Allows for the creation, deletion, and modification of physical (or virtual) displays.                                  |
| displays:list      | Allows for the listing of displays.                                                                                     |
| media:manage       | Allows for the upload and deletion of various media and modification of most media meta.                                |
| media:protect      | Allows the user to protect or unprotect media; protected media cannot be deleted by anyone.                             |
| stream:connect     | Allows the user to establish a streaming connection.                                                                    |
| stream:manage      | Allows for the management (termination) of any streaming connections.                                                   |
| priority:manage    | Allows for the management of priority settings (not implemented yet).                                                   |
| priority:override  | Allows for the override of various priority settings (not implemented yet).                                             |
| priority:cap:[0-7] | Sets a user's priority cap (see "priority" below).                                                                      |

## Displays

Displays represent physical (or virtual) outbound devices on which imagery can be displayed.
They're expected to accept DDP.

## Media

Text or images (static and animated) that can be uploaded to the platform perpetually,
until otherwise removed. Images are rasterized and rendered on the fly on a per-display
basis. Text is currently rasterized at a font 90% of the height of the display and centered
vertically. Media is then subjected to resizing and potential animation.

### Resizing

Media is resized to fit the target screen. The options are `stretch`, `zoom`, and `crop`.
- `stretch` means that the media will scale both horizontally and vertically, without necessarily
  maintaining aspect ratio, both up and down until the media fits the display exactly.
- `zoom` means that the media will be scaled up or down while maintaining aspect ratio until
  the entire image is displayed to the fullest extent possible. This may result in black
  areas on the esoteric display if the ratio of the media does not match the ratio of the display.
- `crop` means that the media will be scaled up or down until no "dead" zones on the monitor
  exist, while maintaining aspect ratio and secondarily prioritizing the amount of imagery that
  is viewable. In this case, part of the image may be chopped off, but could become visible again
  if set to marquee (see more on that below). Note: the `crop` value is recommended for text media!

### Marquee

Static images and text can be set to marquee. (The platform does not support the marquee of
animated images!) They can be set to marquee from one side of the screen to the other, in the
four cardinal directions of the screen. This one should be fairly self-explanatory.

## Streams

Streams are tunnels that establish a client to one or more displays. The platform opens an ephemeral
UDP port that can be connected to by anyone, which will then be forwarded to the set of displays
specified at tunnel creation.

# Minor Models

## Priority

Each display rotates through various media and streams at its disposal. It does this with a strict
priority queue. Priority is designated as an integer between 0 and 7 (inclusive), with 0 being "highest"
priority. Displays will only cycle through media and streams assigned to it of the highest priority,
discarding any of a lower priority. This allows users or systems to interject when necessary.

Users have a priority cap associated with them (which defaults to 7), which means that they can only
assign a priority at or below that cap. If a user is assigned to one or more roles that collectively
have multiple priority cap permissions, the highest priority wins. This means that if a user Alice
is assigned to three roles Butcher (with priority caps 4 and 5), Baker (with priority cap 5), and
Candlestick Maker (with priority cap 6), the Alice's effective priority cap will be 4 and she will
be able to create media or establish streams with priorities 4, 5, 6, or 7.

Media managers can manage other aspects of media, but if they modify the priority level of that media,
it must adhere to their current effective priority cap.

## Colors

Each display is associated with a color encoding scheme: grayscale, RGB, RGBW, and HSL. This is directly
associated with the DDP specification. As streaming users essentially use the display manager as a
direct proxy for their UDP/DDP streams, color encoding settings essentially have no effect on streams.
The esoteric displays themselves are expected to handle DDP streams appropriately. The setting itself
is really only used when rendering persistent media saved to the platform so that it looks mostly sane
when the platform drives the UDP/DDP stream itself.

## Channel Depth

This is also highly coupled to DDP. Essentially, this determines how many bits are used to describe a
particular channel. The options are 1, 4, 8, 16, 24, or 32 bits per channel. It should be noted that
if a channel is allocated less than an entire byte (e.g. in the case of a per-channel bit depth of
1 or 4), then the rest of the byte is padded. This prioritizes esoteric display driver compute cycles
(which are often executed on smaller devices e.g. ESP32 microcontrollers) over bandwidth (which is
fairly cheap these days).