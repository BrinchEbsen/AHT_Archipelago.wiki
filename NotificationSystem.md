# Notification System

Also printed in the Dolphin log window on boot is the addresses for the values controlling the notifications shown on screen.

To show a notification, the client sets the color of the text, writes a UTF-16 string, then sets the timer for how long in frames the notification should show. As soon as the timer is set to a non-zero value, the game displays the notification while ticking the timer down. It stops when the timer reaches 0. The client can also force a notification off by setting the timer to 0.

## `ap_notification_color`

Type: 4-byte RGBA hex color

The color of the notification text. Stored in a custom RGBA format where each component is a byte ranging from 0 to 0x80. Full white is 0x80808080.

## `ap_notification_timer`

Type: U32

The time remaining for the current notification in frames (60 = 1 second).

## `ap_notification_text_buffer`

Type: UTF-16 string

The null-terminated UTF-16 string the game will print to the screen for the notification. 256 characters max.
