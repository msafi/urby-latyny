# Urby-Latyny (UL)

_Version 1.0_

The Urby-Latyny (عربي لاتيني) script is a proposed way to formalize writing Arabic using Latin letters, while trying to maintain English language sound associations when possible.

It looks like this...

**Arabic:**

> اليوم كان هادي شوي، فقررت أطلع أمشي شوي بالشارع وأغيّر جو. الجو كان لطيف والناس ماشية على راحتها، وكل واحد مشغول بأموره. بعدين رجعت عالبيت، عملتلي فنجان قهوة وقعدت أفكر بشوية أشياء كنت مأجلها من زمان. مرات الواحد بس يحتاج وقت بسيط مع حاله عشان يرتاح ويرتب أفكاره.

**Urby-Latyny (UL):**

> alYom kan hady şoy, fqrrt ǎţlu ǎmşy şoy balşaru oǎgy'r jo. alJo kan lţyf oalnas maşyẅ ulaa raḫtha, okl oaḫd mşgol bǎmorh. Budyn rjut ualbyt, umltly fnjan qhoẅ oqudt ǎfkr bşoyẅ ǎşyae knt mǎjlha mn zman. Mrat aloaḫd bs yḫtaj oqt bsyţ mu ḫalh uşan yrtaḫ oyrtb ǎfkarh.

## Motivation

My main pain point with using the Arabic script is that it is poorly supported in software because of its right-to-left orientation.

For example, look at the text below:

### Line 1

> `أ` is an Arabic letter followed by `ب`

### Line 2

> I meant to say `أ` is an Arabic letter followed by `ب`

When GitHub renders `Line 1` (right-to-left) it mixes up the order. I had to start `Line 2` with English (left-to-right) text to make it render correctly.

Mixing Arabic and English is not the only issue with Arabic support in software.

In Microsoft Teams on macOS, every time you want to switch writing from English to Arabic, or vice versa, you have to change the language settings of the whole app and restart it.

WhatsApp on desktop, isn't much better. While it doesn't require a restart, it sometimes insists on showing Arabic using left-to-right orientation, and showing Arabic numerals in reverse order when mixed in with Arabic script.

Moving the cursor or making selections in text that contains both Arabic and English is also problematic. The cursor jumps around, making it hard to predict where it will go when you press the arrow keys.

Arabic support in software seems to come as an afterthought, and it is often buggy and inconsistent. Having a left-to-right Arabic writing system using Latin characters would make Arabic a first-class citizen in software.

## Overview

The first point to emphasize is that UL is not trying to make Arabic sounds using the English language. UL is trying to fully represent the Arabic script as it is using Latin characters.

Let me explain.

In sound-based writing systems (like Arabizi), the word `كتاب` is written as `kitab`, but in UL, it is written as `ktab` because `ك` is `k`, `ت` is `t`, `ا` is `a`, and `ب` is `b`. The `i` sound of `kitab` is not shown in UL because it's not shown in the Arabic script word `كتاب`.

UL is a strict 1-to-1 mapping between Arabic characters and Latin characters.

While sound-based systems are easy to read for English speakers, they are inconsistent and dialect specific. Take the phrase `حبيب القلب` for example. An Egyptian might write that phrase as `7abib el2alb`, while a Saudi might write `7abib algalb`, and another person might write `7abib alqlb`. But in UL, it would be `ḫbyb alqlb` for all dialects. It's up to the reader how they want to say it.

The benefit of Arabizi is that if you know English, you can more easily read it. You just need to learn a few mappings like that `7` is `ح` and `2` is `ء` and the rest is normal English, but Arabizi is not Arabic. It's English trying to simulate Arabic.

UL, on the other hand, is just Arabic, written in Latin characters. The downside is that it is not as intuitive to read for English speakers. It requires learning and practice. Although, one of the design goals is to minimize the learning curve by using intuitive character mappings based on English sound associations.

### Design Decisions

To explain UL's design decisions, let's start with a thought experiment.

What if I asked you "Assign each Arabic character to a Latin character, to make a Latin-based Arabic writing system." How would you do it?

You might start by assigning `ا` to `a`, `ب` to `b`, `ت` to `t`, and so on. That's a good start, and it's what UL does. But then you will run into a roadblock.

#### Character count

While the Arabic alphabet is made up of just 28 letters, in writing, it has a lot more. For example, `ا`, has variations such as `أ`, `آ`, and `إ`. `ي` has `ى` and `ئ`. There's also `ة`, `ء`, `ؤ`, and others. In total, you'll find that you'll need 37 Latin characters to represent all the Arabic characters used in writing. But English only has 26 letters.

To solve this, UL uses decorated Latin characters. For example, `أ` is represented by `ǎ`, `ض` is represented by `ḑ`, and so on.

#### Diagraphs (two-letter combinations)

English uses diagraphs (two-letter combinations) to represent certain sounds, such as `sh` for the `ش` sound, `th` for the `ث` sound.

UL avoids using diagraphs because they can cause confusion. For example, if we use `sh` for `ش`, then the word `سهل` would be written as `shl`, which is the same as how we would write `شل`. This would make it impossible to distinguish between the two words in UL.

So Arabic sounds that exist in the English language, but are not represented by a single English letter, are represented by decorated characters in UL. For example, `ش` is represented by `ş`, not `sh`. `خ` is represented by `ķ`, not `kh`. And so on.

#### Leftover English letters

There are letters in the English alphabet that have no sound association with Arabic. For example, `v`, `p`, `w`, and `x`.

There are also Arabic sounds that are represented in English more than once. For example, `j` and `g`, `o`, `u` and `w`, `y` and `i`, `s` and `c`, etc.

UL tried its best to give each leftover letter a job to do. The explanation for those jobs is provided below in the "Character Mappings" section.

#### Typing

UL prioritizes ease of typing. Users could type any character in UL using no more than two keystrokes. That means that each base letter can't have more than one decorated version.

So `s` and `ş`, `t` and `ţ`, `k` and `ķ`, `d` and `ḑ`, etc.

The `v` key is reserved for adding an accent to the previous letter. For example, to type `ض`, the user can type `d` followed by `v` to get `ḑ`. To type `ش`, the user can type `s` followed by `v` to get `ş`.

This simplifies typing and allows UL to be supported by a standard QWERTY keyboard.

## Character mappings, harakat, and special properties

### Character mappings

Below is a full list of the character mappings in UL:

| UL lower-case | UL upper-case | Arabic   |
| ------------- | ------------- | -------- |
| a             | A             | ا        |
| ǎ             | Ǎ             | أ        |
| aa            | Aa            | ى        |
| aa            | Aa            | آ        |
| b             | B             | ب        |
| c             | C             | ص        |
| d             | D             | د        |
| ḑ             | Ḑ             | ض        |
| e             | E             | إ        |
| ě             | Ě             | ء        |
| f             | F             | ف        |
| g             | G             | غ        |
| h             | H             | ه        |
| ḩ             | Ḩ             | ح        |
| ǐ             | Ǐ             | ئ        |
| j             | J             | ج        |
| k             | K             | ك        |
| ķ             | Ķ             | خ        |
| l             | L             | ل        |
| ł             | Ł             | ال       |
| m             | M             | م        |
| n             | N             | ن        |
| o             | O             | و        |
| ǒ             | Ǒ             | ؤ        |
| ṗ             | Ṗ             | ث        |
| q             | Q             | ق        |
| r             | R             | ر        |
| s             | S             | س        |
| ş             | Ş             | ش        |
| t             | T             | ت        |
| ţ             | Ţ             | ط        |
| u             | U             | ع        |
| v             | RESERVED      | RESERVED |
| ẅ             | Ẅ             | ة        |
| x             | X             | ظ        |
| y             | Y             | ي        |
| z             | Z             | ز        |
| z̧             | Z̧             | ذ        |

Some character mappings are self-explanatory, like `a` is `ا`, `b` is `ب`, `d` is `د`, `f` is `ف`, `h` is `ه`, `j` is `ج`, `k` is `ك`, `l` is `ل`, `m` is `م`, `n` is `ن`, `q` is `ق`, `r` is `ر`, `s` is `س`, `t` is `ت`, and `z` is `ز`.

But there are more than a few mappings that require explaining.

Let's start by explaining the decorations.

#### The Decorations

Letters that are decorated because they use a `ء` in their Arabic form are decorated with a caron (the little v shape above the letter). For example

- `a` with a caron, which is `ǎ` is `أ`
- `e` with a caron, which is `ě` is `ء`
- `o` with a caron, which is `ǒ` is `ؤ`
- `i` with a caron, which is `ǐ` is `ئ`

Letters that are decorated because they represent sounds that don't exist in English are decorated with a cedilla (the little tail below the letter). For example:

- `d` with a cedilla, which is `ḑ` is `ض`
- `h` with a cedilla, which is `ḩ` is `ح`
- `k` with a cedilla, which is `ķ` is `خ`
- `s` with a cedilla, which is `ş` is `ش`
- `t` with a cedilla, which is `ţ` is `ط`
- `z` with a cedilla, which is `z̧` is `ذ`

#### aa for ى and آ

`aa` is mapped to both `ى` and `آ`.

The base letter `a` is used for `ا`, and the decorated version `ǎ` is used for `أ`. As explained above, one of the design constraints is that each base letter can only have one decorated version.

So if we can't use a decorated version of `a`, what should we do with `ى` and `آ`?

I decided to use `aa` for both `ى` and `آ`.

The letters `ى` and `آ` are the only two that are represented by a diagraph (two letters) in UL. There are a couple of reasons this works. First, in Arabic, there are no words that contain `ا` followed immediately by another `ا` (`اا`), so `aa` can be used to represent a letter. Second, `ى` only appears at the end of words, and `آ` never appears at the end of words. That makes it possible to distinguish between the two letters even though they are represented by the same diagraph.

So say you wanted to write in UL the following sentence:

> آمال حكت سلمى حكاية

You would write it as:

> Aamal ḩkt Slmaa ḩkayẅ

### c for ص

The `س` sound is provided by `s` in UL. `c` was leftover. `ص`

so it got assigned to `ص`. This is not ideal because `s` and `c` are very close to each other, but it was the best option available.

#### g for غ

The `غ` is traditionally represented by `gh` in English, but since we are avoiding diagraphs and the `g` letter is free anyway (`ج` is represented by `j`), I decided to use `g` for `غ`.

#### ǐ for ئ

Since the job of representing `ي` was taken by `y`, `i` was free, so it got the job of representing `ئ`. This also works well because `i` is close enough to the `ئ` sound.

Arabic:

> هو متفائل بالنتيجة

UL:

> ho mtfaǐl balntyjẅ

But as you may have noticed, the plain `i` doesn't exist in UL. It's always `ǐ`. The reason for this is mainly to provide a visual cue to help readers understand that they are in UL context and not English context.

#### ł for ال

`al` appears very frequently in Arabic writing that it deserves its own character. UL assigns `ł` to represent `ال`. I'm not sure if this is the best choice, but using this character is entirely optional. You can write `al` as normal.

Arabic:

> المملكة العربية السعودية

UL (using `al` for `ال`):

> alMmlkẅ alUrbyẅ alSuodyẅ

UL (using `ł` for `ال`):

> łMmlkẅ łUrbyẅ łSuodyẅ

#### ṗ for ث

`ṗ` for `ث` is not great because it doesn't have a strong sound association with `ث`, but it was the best option available.

We can't use `th` as explained before. Also, `t` and `ţ` are taken. I had to find an available Latin character.

`p` was available, so I decided to assign it to `ث`. However, this didn't work too well because, for some reason, I started mixing up between `p` and `q` in UL. For example, a word like `pqb` would be a valid UL word (`ثقب`) but I was confusing `p` (`ث`) with `q` (`ق`), so I decided to add a dot above the `p` to make it `ṗ` and easier to distinguish from `q`.

So `ثقب` is `ṗqb` in UL.

#### u for ع

The `ع` is a tricky sound. When Arabic is written using English, `ع` is sometimes represented by an `a` as in the name `Ali` (`علي`), sometimes it's represented by an `e` as in the name `Eysa` (`عيسى`), and other times it's represented by an `o` as in the name `Omar` (`عمر`).

I felt that the most appropriate English letter for that sound is `u` because it too is sometimes pronounced as an "ah" as in `uproot` and sometimes as an `oh` as in `Uno`.

And it works as well as could be expected in UL.

Arabic:

> عندي فكرة

UL:

> undy fkrẅ

But again, UL is not English. It's Arabic using Latin characters. So there will be a learning curve!

#### v (RESERVED)

The `v` key is located at a convenient location on the QWERTY keyboard, so it's a great candidate for being the modifier key to add an accent to the previous letter. For example, to type `ض`, you can type `d` followed by `v` to get `ḑ`.

`v` could also be used to remove an accent from the previous letter. UL doesn't have `o`, `w`, `i`. If you tried to type the word `deadline` while in UL mode, you would get `deadlǐne` because UL doesn't have the plain `i`, it has `ǐ` instead. To get the plain `i`, you can type `ǐ` followed by `v` to get `i`.

SHIFT + `v` is used to insert harakat. For example, SHIFT + `v` followed by `a` would insert the haraka for fatha (small-cap A) which is `ᴀ`.

#### ẅ for ة

`ẅ` is used to represent `ة` because all the other letters, such as `t`, `ţ`, `h`, `ḩ`, `a`, and `ǎ` are taken. `w` was available, so it got assigned to `ة`. But since plain `w` has a strong sound association with `و`, I decided to use the decorated version `ẅ` for `ة` instead. The two dots in `ẅ` look like the two dots in `ة`, so they provide a nice visual cue.

### Harakat

UL also supports harakat, which are represented by specific characters:

| Haraka        | UL                            |
| ------------- | ----------------------------- |
| فتحة          | ᴀ (small-cap A)               |
| ضمة           | ᴏ (small-cap O)               |
| كسرة          | ᴇ (small-cap E)               |
| سكون          | Not supported yet             |
| شدة           | `'` (Apostrophe)              |
| شدة + فتحة    | 'ᴀ (apostrophe + small-cap A) |
| شدة + ضمة     | 'ᴏ (apostrophe + small-cap O) |
| شدة + كسرة    | 'ᴇ (apostrophe + small-cap E) |
| تنوين بالفتحة | ɴ (small-cap N)               |
| تنوين بالضمة  | ᴏɴ (small-cap ON)             |
| تنوين بالكسرة | ᴇɴ (small-cap EN)             |

Here are a couple of examples of how harakat are used in UL:

Arabic:

> السَّلامُ عَلَيْكُم ورَحْمَةُ اللهِ وَبَرَكاتُهُ

UL:

> alSᴀlamᴏ Uᴀlᴀykᴏm oRᴀḫmᴀẅᴏ Allhᴇ oBᴀrkᴀtᴏhᴏ

Arabic:

> شُكْرًا جَزِيلًا

UL:

> Şᴏkraɴ jᴀzᴇylaɴ

While the UL versions are not as elegant as the Arabic versions, the harakat in the UL version are easier to see due to their size.
