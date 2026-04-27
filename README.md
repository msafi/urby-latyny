# Urby-Latyny (UL)

_Version 1.0_

**Urby-Latyny (عربي لاتيني)**, or **UL**, is a way to write Arabic using Latin letters.

The main reason for UL is simple: Arabic is written right to left, and a lot of software handles that badly. UL makes Arabic text go left to right, so it behaves more like English text in apps, code editors, websites, chats, and documents.

It looks like this:

**Arabic:**

> اليوم كان هادي شوي، فقررت أطلع أمشي شوي بالشارع وأغيّر جو. الجو كان لطيف والناس ماشية على راحتها، وكل واحد مشغول بأموره. بعدين رجعت عالبيت، عملتلي فنجان قهوة وقعدت أفكر بشوية أشياء كنت مأجلها من زمان. مرات الواحد بس يحتاج وقت بسيط مع حاله عشان يرتاح ويرتب أفكاره.

**Urby-Latyny:**

> alYom kan hady şoy, fqrrt ǎţlu ǎmşy şoy balşaru oǎgy'r jo. alJo kan lţyf oalnas maşyẅ ulaa raḫtha, okl oaḫd mşgol bǎmorh. Budyn rjut ualbyt, umltly fnjan qhoẅ oqudt ǎfkr bşoyẅ ǎşyae knt mǎjlha mn zman. Mrat aloaḫd bs yḫtaj oqt bsyţ mu ḫalh uşan yrtaḫ oyrtb ǎfkarh.

## Why I made this

My main problem with Arabic script is not the script itself. Arabic script is beautiful.

The problem is software.

A lot of software still struggles with right-to-left text. It gets even worse when Arabic is mixed with English, numbers, links, code, usernames, or file names.

For example, look at this:

### Line 1

> `أ` is an Arabic letter followed by `ب`

### Line 2

> I meant to say `أ` is an Arabic letter followed by `ب`

When GitHub renders the first line, the order can look wrong because the line starts with Arabic. In the second line, starting with English helps GitHub understand the direction better.

That is a tiny example, but this kind of thing happens everywhere.

In Microsoft Teams on macOS, switching between Arabic and English can be annoying. In WhatsApp Desktop, Arabic can sometimes show in the wrong direction, especially with numbers mixed in. In many apps, moving the cursor through mixed Arabic and English text feels random.

UL is an attempt to avoid those problems by writing Arabic left to right.

## What UL is trying to do

UL is not trying to write Arabic words the way English speakers hear them.

It is trying to write the Arabic letters themselves using Latin letters.

For example, the Arabic word:

> كتاب

is written in UL as:

> ktab

Not `kitab`.

Why?

Because the Arabic word is made of these letters:

> ك ت ا ب

So UL writes those letters as:

> k t a b

The short `i` sound in `kitab` is not written in the Arabic word, so it is not written in UL either.

That is the main idea.

UL follows the Arabic spelling, not the pronunciation.

## How this is different from Arabizi (used often in texting)

Arabizi is usually based on sound.

For example, the phrase:

> حبيب القلب

might be written in Arabizi in different ways:

- `7abib el2alb`
- `7abib algalb`
- `7abib alqlb`

Different people write it differently depending on dialect, habit, or personal preference.

UL does something different. It follows the Arabic letters:

> ḫbyb alqlb

So the spelling stays the same. You can still pronounce it however you normally pronounce Arabic.

In short:

_Arabizi tries to write how Arabic sounds._

_UL tries to write how Arabic is spelled._

## The basic rules

UL tries to follow a few simple rules:

1. One Arabic letter should usually become one UL letter.
2. Avoid two-letter combinations like `sh`, `th`, and `kh` when possible.
3. Use letters that feel familiar when possible.
4. Keep typing simple.
5. Accept that a few letters will be weird at first.

Some mappings are obvious:

| Arabic | UL  |
| ------ | --- |
| ا      | a   |
| ب      | b   |
| ت      | t   |
| د      | d   |
| ف      | f   |
| ك      | k   |
| ل      | l   |
| م      | m   |
| ن      | n   |
| ر      | r   |
| س      | s   |
| ز      | z   |

Others need special characters:

| Arabic | UL  |
| ------ | --- |
| أ      | ǎ   |
| ء      | ě   |
| ؤ      | ǒ   |
| ئ      | ǐ   |
| ح      | ḩ   |
| خ      | ķ   |
| ش      | ş   |
| ط      | ţ   |
| ض      | ḑ   |
| ذ      | ẓ   |

And some are just the best available option:

| Arabic | UL  |
| ------ | --- |
| ص      | c   |
| غ      | g   |
| ث      | ṗ   |
| ع      | u   |
| ة      | ẅ   |
| ظ      | x   |

## Full letter list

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
| ẓ             | Ẓ             | ذ        |

## Why not use `sh`, `th`, and `kh`?

English often uses two letters to write one sound:

- `sh`
- `th`
- `kh`
- `gh`

But that causes problems in UL.

For example, if `sh` means `ش`, then how would you write `سهل`?

The word `سهل` is made of:

> س ه ل

So it would become:

> shl

But `شل` would also become:

> shl

Now two different Arabic words look exactly the same.

That is why UL uses `ş` for `ش` instead of `sh`.

So:

| Arabic | Not UL | UL  |
| ------ | ------ | --- |
| ش      | sh     | ş   |
| خ      | kh     | ķ   |
| غ      | gh     | g   |
| ث      | th     | ṗ   |

## Why the accents look the way they do

UL mostly uses two kinds of marks.

### The little mark above the letter

This is used for letters related to hamza:

| Arabic | UL  |
| ------ | --- |
| أ      | ǎ   |
| ء      | ě   |
| ؤ      | ǒ   |
| ئ      | ǐ   |

### The mark on the letter

| Arabic | UL  |
| ------ | --- |
| ح      | ḩ   |
| خ      | ķ   |
| ش      | ş   |
| ط      | ţ   |
| ض      | ḑ   |
| ذ      | ẓ   |

Most of these are stable single Unicode characters. `ẓ` replaces the older `z̧` form because it avoids combining-mark issues while still reading as a modified `z`.

The goal is not to make every letter perfect. The goal is to make the system easy enough to learn and easy enough to type.

### `aa` for `ى` and `آ`

UL uses `aa` for both `ى` and `آ`.

This is not perfect, but it works because they usually appear in different places:

- The `ى` comes at the end of a word.
- The `آ` comes at the beginning or middle of a word.

Example:

**Arabic:**

> آمال حكت سلمى حكاية

**UL:**

> Aamal ḩkt Slmaa ḩkayẅ

### `c` for `ص`

`s` is already used for `س`, so `ص` needed something else.

`c` is not perfect, but it is close to `s`, easy to type, and available.

### `g` for `غ`

`غ` is often written as `gh`, but UL avoids two-letter combinations.

Since `j` is used for `ج`, `g` is available, so UL uses `g` for `غ`.

### `ǐ` for `ئ`

`ي` is already `y`, so `i` was available.

UL uses `ǐ` instead of plain `i` because plain `i` looks too much like normal English text.

Example:

**Arabic:**

> هو متفائل بالنتيجة

**UL:**

> ho mtfaǐl balntyjẅ

### `ṗ` for `ث`

UL cannot use `th`, because that would create confusion.

`t` is already `ت`, and `ţ` is already `ط`, so `ث` needed another letter.

`p` was available, but plain `p` looked too easy to confuse with other letters. UL uses `ṗ` because it is a stable single Unicode character and still feels like a modified `p`.

Example:

**Arabic:**

> ثقب

**UL:**

> ṗqb

### `u` for `ع`

`ع` is hard because English does not have this sound.

Different people write it different ways in English. For example:

- Ali (علي)
- Eysa (عيسى)
- Omar (عمر)

UL uses `u` because it is available and can sit in that general vowel-like space without choosing one dialect pronunciation.

Example:

**Arabic:**

> عندي فكرة

**UL:**

> undy fkrẅ

### `ẅ` for `ة`

Most obvious letters for `ة` were already taken.

`t`, `h`, and `a` all already have jobs.

So UL uses `ẅ`. The two dots help remind you of the two dots in `ة`.

### `x` for `ظ`

`ظ` is another letter that does not have a simple English match.

UL uses `x` because it was still available, it is easy to type, and it already feels like a strong or unusual sound in many Latin-based writing systems.

Example:

**Arabic:**

> ظرف

**UL:**

> xrf

## Harakat

UL can also write harakat, but they are optional.

Most of the time, you do not need them, just like in normal Arabic.

| Haraka        | UL                |
| ------------- | ----------------- |
| فتحة          | ᴀ                 |
| ضمة           | ᴏ                 |
| كسرة          | ᴇ                 |
| سكون          | Not supported yet |
| شدة           | `'`               |
| شدة + فتحة    | 'ᴀ                |
| شدة + ضمة     | 'ᴏ                |
| شدة + كسرة    | 'ᴇ                |
| تنوين بالفتحة | ɴ                 |
| تنوين بالضمة  | ᴏɴ                |
| تنوين بالكسرة | ᴇɴ                |

Notice that the letters above are all small capital letters. Here is the `A` next to its small capital version:

`Aᴀ`

The small version is the one used for harakat in UL. This is to make them more visible and distinguishable from the regular letters.

Examples:

**Arabic:**

> السَّلامُ عَلَيْكُم ورَحْمَةُ اللهِ وَبَرَكاتُهُ

**UL:**

> alSᴀlamᴏ Uᴀlᴀykᴏm oRᴀḫmᴀẅᴏ Allhᴇ oBᴀrkᴀtᴏhᴏ

**Arabic:**

> شُكْرًا جَزِيلًا

**UL:**

> Şᴏkraɴ jᴀzᴇylaɴ

The UL version is not as pretty as Arabic script, but the harakat are bigger and easier to see.

## Typing UL

UL prioritizes ease of typing.

The first planned implementation is a desktop keyboard layout. The goal is that every UL character can be typed with no more than two keystrokes on a standard QWERTY keyboard.

For example:

| Type this    | Get this | Arabic |
| ------------ | -------- | ------ |
| `v` then `d` | `ḑ`      | ض      |
| `v` then `h` | `ḩ`      | ح      |
| `v` then `k` | `ķ`      | خ      |
| `v` then `s` | `ş`      | ش      |
| `v` then `t` | `ţ`      | ط      |
| `v` then `z` | `ẓ`      | ذ      |

Some UL letters do not need the `v` key because there is only one version of that letter in UL:

| Type this | Get this | Arabic |
| --------- | -------- | ------ |
| `p`       | `ṗ`      | ث      |
| `i`       | `ǐ`      | ئ      |
| `w`       | `ẅ`      | ة      |

Harakat can use a separate modifier, such as `Shift` + `v`:

| Type this               | Get this | Haraka        |
| ----------------------- | -------- | ------------- |
| `Shift` + `v`, then `a` | `ᴀ`      | فتحة          |
| `Shift` + `v`, then `o` | `ᴏ`      | ضمة           |
| `Shift` + `v`, then `e` | `ᴇ`      | كسرة          |
| `Shift` + `v`, then `n` | `ɴ`      | تنوين بالفتحة |

This input method is only a starting point. The writing system is the important part. The exact keyboard layout can change if a better typing experience is found.

## Status

UL is still experimental.

The letter choices, harakat, and keyboard layout may change as the system gets tested more. The goal is to keep the system simple enough to learn, practical enough to type, and close enough to Arabic spelling that Arabic readers can recognize it.

UL is not meant to replace Arabic script. It is just another way to write Arabic when left-to-right text is easier to work with.
