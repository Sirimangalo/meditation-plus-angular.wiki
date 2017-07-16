<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Meditation statistics graph](#meditation-statistics-graph)
- [Alarm sound](#alarm-sound)
- [Logging offline sessions](#logging-offline-sessions)
- [Giving Anumodanā](#giving-anumodan%C4%81)
- [Commitment Status](#commitment-status)
- [Screenshots](#screenshots)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

The _Meditation_ tab allows you to post a meditation session to the app and view sessions currently in progress by others. The list of sessions also shows recently completed sessions below the active ones. Above the list there is a graph with the numbers 0-23 below it. The numbers represent hours of the day, and the current hour is highlighted (this is based on UTC standard time if you haven't set your timezone in your profile). The bar graphs represent total minutes of meditation per hour for the last month, meant to give an idea of when you are most likely to find other meditators online.

#### Meditation statistics graph

At the top of the page there is a graph showing the hours of a day from 1 to 23 and the amount of minutes that were totally spend by users meditating in each hour.

#### Alarm sound

There are three possible ways for getting a sound signal when the meditation is over:

1. The standard alarm using a timer of the browser. This will work on most devices if they don't fall into a sleep mode after some time (after ca. 15-20 minutes). On mobile devices the sound will most likely not play because the device will stop the execution of the timer in the browser for the matter of security or battery saving.

2. Tricking your browser by playing a static sound file in the background which only contains silence and the alarm sound at the correct time. This method seems to work good on mobile devices (tested with Android). In order to use this feature, activate the **stable bell** option in the profile settings. The sound files are limited to the following combinations of walking and sitting:

|walking|sitting|
|:-----:|:-----:|
|5|5|
|10|10|
|15|10|
|...|...|
|115|115|
|120|120|

... or any of these values as **only** walking or sitting. **Please note** that this feature might consume up to ~ 1.5 MB of traffic (for downloading the sound file) and this will only work, if the browser supports the `.ogg` format (see [here](https://www.w3schools.com/html/html5_audio.asp)).

3. You can also activate in the profile settings to receive Push notifications in your browser (not Safari). This will show a little notification pop-up without a sound in your browser. On some mobile devices this can trigger the standard notification sound even if the phone is in sleep mode as an alarm.

#### Logging offline sessions

see [Profile Settings](Profile)

#### Giving Anumodanā

A user can give Anumodanā to all users meditating (can be interpreted as a 'thumbs up') by clicking on the :pray: icon at the top of the list.

#### Commitment Status

A box with the current commitment status will appear if the user has one. See [commitment](Commitment).

#### Screenshots

[[res/screen_meditation.png]]