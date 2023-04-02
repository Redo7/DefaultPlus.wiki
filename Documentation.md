# Setup
`Currency Symbol` - Symbol used in donation alerts

`Align Messages` - To which side of the widget box should the messages align

`Chat Direction`
* *Ascending* - Messages start appearing at the bottom and go up as other messages flow in
* *Descending* - Messages start appearing at the top and go down as other messages flow in

`Message gap` - How much pixels of empty space should be added between messages

`# of messages visible simultaneously` - Maximum number of messages visible at the same time

`Hide after #s (999 to disable)` - How many seconds should a message stay on screen? Set it to 999 to make them stay on permanently

`Ignored users: (separated by comma)` - Users which messages you don't want to appear on the widget. Usernames separated by comma (ex. some-user, some-bot)

`Show messages starting with "!"` - Should messages starting with "!" be visible on the widget?

`Show pronouns` - Should pronouns be displayed next to the chatters username?
* Requires the chatter to have logged in to [pronouns.alejo.io](https://pronouns.alejo.io/).
* If the chatter has not done that, the text will not be displayed for them.

`Animation In` - Animation used for appearing messages

`Animation Out` - Animation used for disappearing messages
* Used when the amount of total messages visible on screen is greater than the amount set in `# of messages visible simultaneously`
* Used when the amount of time set in `Hide after #s (999 to disable)` passes

# Typography

`Font name` - Name of the font you want to use. You can find the list of available fonts on [fonts.google.com](https://fonts.google.com)

`Font size` - Font size in pixels

`Emote size` - Emote size in pixels

`Font colour` - Colour used for chat messages

# Badges

`Show badges next to usernames` - Should badges be displayed next to usernames

`Gap between badges` - How many pixels of empty space should be between each badge

# Nicknames

`Nickname Colour`
* *Twitch Colour* - Uses the colour users can set in the chat on twitch.tv
* *Custom* - Use colour set in `Custom nick colour`

`Custom nick colour` - A static nick colour

`Reply nick highlight colour` - What colour should the nicknames in replies be? Also used for @tags in messages

`Add a shadow to nicknames` - Should nicknames have a shadow added to them

`Nickname shadow colour` - What colour should the nickname shadow be
* *Twitch Colour* - Uses the colour users can set in the chat on twitch.tv
* *Custom* - Use colour set in `Custom nickname shadow (Colour)`

`Custom nickname shadow (Colour)` - A static shadow colour

`Custom nickname shadow (CSS)` - CSS text-shadow settings excluding the colour which is set in `Custom nickname shadow (Colour)`.
* Syntax: `offset-X offset-Y blur-radius`
###### Offset-X - How many pixels should the shadow be moved on the X axis
###### Offset-Y - How many pixels should the shadow be moved on the Y axis
###### Blur-radius - How blurry should the shadow be

# Messages

### Message backgrounds use CSS's linear-gradient() function, even if they appear to be solid backgrounds without a gradient. The reason for that is so alert gradients can be applied on top of them regardless of the background

`Background style` - Value in parenthesis is the opacity value
* *None* - No background
* *Solid* - Solid black background (35%)
* *Gradient Right-Left* - Gradient: Black (35%) - Black (0%)
* *Gradient Left-Right* - Gradient: Black (0%) - Black (35%)
* *Gradient Center* - Gradient: Black (0%) - Black (35%) - Black (0%)
* *Custom* - Background specified in `Custom message background`

`Custom message background`
* *linear-gradient()* - This is the only thing this fields accepts, regardless of whether you want a solid background or a gradient.
* Syntax: `linear-gradient(angle, colour, colour...)`
###### Angle - degrees
###### Colour - #HEX, RGB(), RGBA() <-Recommended
##### Colours can be added on infinitely
##### To use a solid background, you can simply do `linear-gradient(0deg, #HEXCODE, #HEXCODE)`
##### You can easily generate gradients with tools like [cssgradient.io](https://cssgradient.io/)

`Corner rounding` - How round should the corners be

`Add a shadow to messages` - Should message text have a shadow added to it

`Message shadow` - CSS's text-shadow property
* Syntax: `colour offset-X offset-Y blur-radius`
###### Colour - #HEX, RGB(), RGBA() <- Recommended
###### Offset-X - How many pixels should the shadow be moved on the X axis
###### Offset-Y - How many pixels should the shadow be moved on the Y axis
###### Blur-radius - How blurry should the shadow be

# Alerts

`Show follows` - Should follow alerts be shown? ex. `Redo_7 just followed!`

`Show subscriptions` - Should subscription alerts be shown? ex. `sigmacw just subscribed!`

`Show Resubscriptions` - Should resubscription alerts be shown? ex. `Melonturtle subscribed for 2 months!`

`Show gifted subscriptions (Direct)` - Should direct gifted subscription alerts be shown? ex. `Fletscherrr gifted a sub to eternum!`

`Show gifted subscriptions (Bulk)` - Should bulk gifted subscription alerts be shown? ex. `Faltri gifted 5 subs`

`Show donations` - Should donation alerts be shown? ex. `geometriccs donated $10!`

`Minimum donation amount to display` - Only donations where the amount is higher than what is set here will be displayed

`Show cheers (Bits)` - Should cheer alerts be shown? ex. `aerlya cheered X1000!`

`Minimum cheer amount to display` - Only cheers where the amount is higher than what is set here will be displayed

`Show raids` - Should raid alerts be shown? ex. `xootynator is raiding with 300 viewers!`

# Sound

`Alert sound` - Sound file playing when the alert happens

`Alert sound volume` - How loud will the sound play. Set to 0 in order to mute

# Fields

`Check for updates 'onWidgetLoad'` - Should the widget check for updates when it's initialized. That includes launching OBS, changing scenes in OBS, opening the StreamElements overlay, or adding the widget to an OBS scene

`CHECK FOR UPDATES` - Manually make the widget check for updates