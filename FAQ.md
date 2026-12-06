> _What is [WhatBPM]?_

This is a daily updated information resource for [EDM] producers, answering questions such as
what [BPM] / [root note] / [key] / [track length] to use for a new production, what [labels][label] to look at, how many tracks to put in a release, and what [EDM] genres and sub-genres are the most trending, and so on.

Please read the [welcome section][WhatBPM].

> _Do you have a video that quickly describes the project?_

Sure, here you go:

[![WhatBPM Promo Video](https://raw.githubusercontent.com/sergree/whatbpm/main/images/yt_thumbnail.png)][Video]

> _Why does my [EDM] production need this?_

Please read the [welcome section][WhatBPM] too. In a nutshell, it increases your chances of being released on a [label] or included in the [mix].

> _Where do you get the data from?_

**WhatBPM** currently analyzes the Top 100 charts for each genre from [Beatport].
It turns out more than 3000 tracks daily. 
We may also consider analyzing the SoundCloud, Spotify, and Apple Music charts in the future.

> _Is [WhatBPM] also suitable for non-electronic music?_

**WhatBPM** provides analytics only for [EDM] genres rotating on [Beatport].
But despite this, you can use this data for inspiration, education, and any other purposes.

> _What do you do if the number of tracks is the same for some values?_

**WhatBPM** gives more weight to tracks with a higher position in the charts. 
If 3 tracks from high positions have the `A` [root note], and 3 tracks from low positions have the `D#` [root note], then the `A` [root note] wins.

> _That is not called a [root note], but a [tonic][root note], man._

Yep, but the term "[root note]" is more widely used in the [EDM] community.

> _I see that you are only showing the top values. How can I find out more?_

Sure, here you go - [latest.json]. This file is updated daily.

Just feed it to a [JSON beautifier].

> _Why do you count keys and root notes separately?_

I decided to separate these concepts here, because sometimes you just need to know which [root note] to start producing from.
And sometimes, you need to know exactly what is the most used [key / scale][key].

> _What is 8A / 1m? This is the first time I have seen it._

These are the key values used in **Harmonic Mixing**. This is one of the fundamental mixing techniques of successful DJs.

- `8A` is `A min` in the [Camelot Wheel](https://mixedinkey.com/harmonic-mixing-guide/) notation
- `1m` is `A min` in [Traktor's Open Key](https://blog.native-instruments.com/harmonic-mixing-rules-and-how-to-break-them/) notation

These wheels are based on the classic [Circle of Fifths](https://en.wikipedia.org/wiki/Circle_of_fifths).

In a nutshell, the idea is that close [keys][key] mix well with each other.
For example, `8A` mixes well with `7A`, `9A`, and `8B`.
This means that `A min` tracks mix well with `D min`, `E min`, and `C maj`.

> _You wrote that WhatBPM will be around forever. Is this true? What if you run out of funds?_

Hosting and data updates are backed by GitHub completely free of charge for us.
This means that if me or my town is gone, **WhatBPM** will continue to work.
Read this `Forever` as `as long as GitHub and Microsoft exist`.

> _I still don't believe this will increase the success of my [EDM] production, I feel like you're selling me a dummy._

It will increase it. It is a fact, bro.

[I've been working in EDM production since 2006][Explicit], and I've seen so many good tracks rejected by [DJs][mix] and [labels][label]. Especially in [VA compilations]!

It's a pain for a DJ when your track doesn't fit in terms of:
1. [Key][key] & [Tempo][BPM]
2. [Structure][arrangement]
3. [Energy][Mastering]

The **1st case** is solved by [WhatBPM]. 

The **2nd case** can be solved by the correct [arrangement] in your DAW. 

And the **3rd case** can be solved by my other tool - [Matchering].

> _You are fundamentally doing the wrong thing. First [Matchering], now this. Your activity kills the uniqueness of artists' styles._

You can basically continue to live in your dreams, in which absolutely everyone needs your production like air.
But the reality is that you need to take care of the quality, format, and usability of your [EDM] production.

[WhatBPM] and [Matchering] are created for promising [EDM] producers who **do care**.

Your own uniqueness and style can be successfully applied in melody composition, arrangement, sound design, and much more.
And by adopting the generally accepted norms of your [EDM] genre, your music will become only more amazing. ✨

Not to mention how much time you can save, and devote your time to real art instead of going through the motions of a boring routine.

> _I've always produced drum & bass at 87 [BPM]. What the hell is 174? LOL_

87 [BPM] and 174 [BPM] are the same from a **musical point of view**.
Try multiplying 87 by 2.
The source data contains tracks of both [BPM] values, although **musically** their tempos are identical.
Therefore, we bring all [BPM] values to this range: from 91 to 182.

> _Your website looks like 💩 on my device._

You probably need to stop using Windows 7 or Internet Explorer. 🤷

> _I would like to use your data in my application, how can I do it?_

Please go to the [For Developers](https://github.com/sergree/whatbpm/wiki/For-Developers) section.

> _How was WhatBPM made?_

Please read [this habr article](https://habr.com/ru/post/714538/).

> _How can I help your project?_

You can help the project by [buying me a coffee][BMC]. ☕

Thank you!

> _Why did you choose [Rust]? Are you a hipster?_

[Rust] is [moe], bruh.
It **will** surpass C/C+, as well as all sorts of GC languages. Yes, I'm a fanatic. 🤓

[WhatBPM]: https://sergree.github.io/whatbpm/
[BPM]: https://en.wikipedia.org/wiki/Tempo
[root note]: https://en.wikipedia.org/wiki/Tonic_(music)
[key]: https://en.wikipedia.org/wiki/Key_(music)
[track length]: https://en.wikipedia.org/wiki/Duration_(music)
[label]: https://en.wikipedia.org/wiki/Record_label
[mix]: https://en.wikipedia.org/wiki/DJ_mix
[EDM]: https://en.wikipedia.org/wiki/Electronic_dance_music
[Video]: https://www.youtube.com/watch?v=dc8o9dlAjnA "WhatBPM - Best BPM / Key / Root Note for Your EDM Production"
[Beatport]: https://www.beatport.com/
[latest.json]: https://sergree.github.io/whatbpm/latest.json
[JSON beautifier]: https://jsonformatter.curiousconcept.com/
[Explicit]: https://www.beatport.com/release/inspiration-feeling/1834179
[VA compilations]: https://en.wikipedia.org/wiki/Compilation_album
[Matchering]: https://github.com/sergree/matchering
[arrangement]: https://en.wikipedia.org/wiki/Arrangement
[Mastering]: https://en.wikipedia.org/wiki/Mastering_(audio)
[BMC]: https://t.me/tribute/app?startapp=de85
[Rust]: https://www.rust-lang.org/
[moe]: https://en.wikipedia.org/wiki/Moe_(slang)
