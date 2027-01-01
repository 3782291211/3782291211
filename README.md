<p>
  <a href="https://3782291211.vercel.app/about#machine"><picture>
    <source media="(max-width: 500px)" srcset="images/hello-phone.svg">
    <img src="images/hello.svg" width="100%" alt="Hello, my name is 3782291211. A small pixelated face peers over the end of the number. Still using a name? Upgrade to a number.">
  </picture></a>
</p>

**3782291211** is pronounced *three seven eight, two two nine, twelve eleven*. Just don’t try to say that three times while stirring your tea. The last person who did is now **652998636**, and a cat.

My website is [3782291211.vercel.app](https://3782291211.vercel.app). That address, for some reason, was still available.

For a while I tried a human name, with letters and everything. But by then the number had become more relatable than my real name, so I rolled back the change.

<pre>
<a href="https://github.com/3782291211/3782291211/commit/e1712f0b">e1712f0b</a> Become a number
<a href="https://github.com/3782291211/3782291211/commit/0bad1dea">0bad1dea</a> Try being human
<a href="https://github.com/3782291211/3782291211/commit/600d1dea">600d1dea</a> Revert "Try being human"
</pre>

Those are real commits, and the first one’s ID is my name in hexadecimal. Getting all three to come out like that took 18,690,357,923 attempts, which is more than two for every human alive. Naming things is hard.

After hours I mod games. It’s the same job, with more zombies. There’s a Resident Evil 5 mod on the workbench, and it’ll be released under this same ridiculous name: [3782291211 on Nexus Mods](https://www.nexusmods.com/profile/3782291211/media).

### Get your own number

Every name has a number, and every number has a face. I didn’t catch your name, so I’ve picked a number for you.

<!-- number machine -->
<p><a href="https://3782291211.vercel.app/about#machine"><img src="https://3782291211.vercel.app/api/number" width="448" alt="Pleased to meet you, followed by a number picked just for you and the face that goes with it. Follow the link to get one for your own name."></a></p>

<details>
<summary><b>Could I have a different one?</b></summary>
<br>

<p><img src="images/numbers/652998636.svg" width="96" alt="A pixelated cat."></p>

Certainly. You’re now **652998636**, and a cat.

<details>
<summary><b>One that isn’t a cat?</b></summary>
<br>

<p><img src="images/numbers/3466199029.svg" width="96" alt="A pixelated ghost."></p>

**3466199029**. One previous owner, who hasn’t entirely moved out.

<details>
<summary><b>Something less haunted?</b></summary>
<br>

<p><img src="images/numbers/404.svg" width="96" alt="A few stray pixels where a face should be."></p>

**404**. Face not found.

<details>
<summary><b>One with a face, please.</b></summary>
<br>

<p><img src="images/numbers/3782291211.svg" width="96" alt="The face from the top of this page."></p>

**3782291211**. Sorry, that one’s taken.

<details>
<summary><b>I’d like to speak to the manager.</b></summary>
<br>

Speaking.

</details>
</details>
</details>
</details>
</details>

<details>
<summary><b>Can I use my own name?</b></summary>
<br>

You can, but not in here: GitHub won’t let a README run anything. There’s a machine for it [on my website](https://3782291211.vercel.app/about#machine), or here’s the whole thing in C#, to run on your own computer. Either way, your old name isn’t sent anywhere.

```csharp
var name = string.Join(' ', args).Trim().ToLowerInvariant();

// Numbers are already numbers. Everyone else gets hashed (FNV-1a).
if (!uint.TryParse(name, out var number))
{
    number = 2166136261;
    foreach (var letter in System.Text.Encoding.UTF8.GetBytes(name))
        number = (number ^ letter) * 16777619;
}

Console.WriteLine($"Pleased to meet you, {number}.");

foreach (var digit in number.ToString("X8"))
{
    var bits = Convert.ToByte($"{digit}", 16).ToString("B4");
    var half = bits.Replace("0", "  ").Replace("1", "██");
    Console.WriteLine(string.Concat(half.Reverse()) + half);
}
```

Save it as `machine.cs`, then run `dotnet run machine.cs -- Your Name`. You’ll need .NET 10 or later.

</details>

### The small print

<details>
<summary><b>How I became a number</b></summary>
<br>

They say there are only two hard things in computer science: cache invalidation and naming things. I ran into the second one before I’d written a line of code, on the GitHub sign-up form.

Every sensible username was taken. So was every silly one, usually by someone who hadn’t logged in since 2011. So I went the other way, and set out to find the weirdest name I possibly could: one that no parent would choose, no recruiter could pronounce and nobody would ever mistake for a person.

3782291211 won. I assumed I’d grow out of it. But it has a rhythm, it rolls off the tongue, and before long I was answering to it. Some people are simply better off as a number.

Novelists have a nom de plume. I have a *nom de nombre*.

</details>

<details>
<summary><b>How you become a number</b></summary>
<br>

**By typing your name, you agree to stop using it.** From now on it’s null and void, on all occasions whatsoever, including birthdays. Please allow 28 days for your family to get used to it. You won’t miss it yourself: computers store letters as numbers, so you’ve been one all along. Several, in fact.

**Your letters will be stirred until they’re no longer a name.** The procedure, FNV-1a, is set out in [RFC 9923](https://www.rfc-editor.org/rfc/rfc9923.html), which is as official as the internet gets. It starts with 2166136261. Each letter is XORed in, the result is multiplied by 16777619, and only the last 32 bits are kept. This is what happened to Steve:

| Letter | Stored as | Steve, so far |
| :-- | --: | --: |
| s | 115 | 4127999362 |
| t | 116 | 1263673922 |
| e | 101 | 3108750181 |
| v | 118 | 3309573865 |
| e | 101 | **372211300** |

If you’re not Steve, the small print [on my website](https://3782291211.vercel.app/about#machine) will show you what happens to you.

**A face will be issued to match. Please stop using the old one.** The next section explains where it comes from.

**This is permanent, and valid in all 32 bits.** That isn’t a policy, it’s maths. Endless names lead to each number, so nobody can work out which one was yours.

**You may have to share.** There are only 4,294,967,296 numbers to go round, and over eight billion of you.

</details>

<details>
<summary><b>How a number gets a face</b></summary>
<br>

<p><img src="images/face.svg" width="420" alt="An eight by eight grid of ones and zeros. The ones are lit in orange and form a tiny face in a helmet, above a pair of shoulders. Each row is one digit of E1712F0B, and the left half is a reflection of the right."></p>

In hexadecimal, 3782291211 is E1712F0B. That’s eight digits, so eight rows. Each digit is four bits, read outwards from the middle: the ones are lit and the zeros aren’t. Hold the result up to a mirror, and there I am. The resemblance is uncanny.

</details>

<details>
<summary><b>Known aliases</b></summary>
<br>

What the machines call me. All of these are true.

| Alias | Notes |
| :-- | :-- |
| `0xE1712F0B` | In hexadecimal. For formal occasions. |
| `#E1712F0B` | As a colour. Burnt orange at 4% opacity: technically there, practically invisible. |
| `225.113.47.11` | As an IP address. It’s a multicast one, so I’m addressed to anyone who happens to be listening. |
| `-512676085` | As a signed integer. One bit too few and I become extremely negative. |
| `8 November 2089` | As a date, in Unix time. Keep the day free. |
| `119.9 years` | As a duration, in seconds. It’s also my honest estimate for “just a small change”. |
| `1QJVMKR` | In base 36. It looks like a discount code. It isn’t. I’ve tried. |
| `3 × 3 × 420254579` | In prime factors. So no, I’m not in my prime. |
| `115797459` | GitHub’s own number for me. Nobody calls me that. |

In full, it’s three billion, seven hundred and eighty-two million, two hundred and ninety-one thousand, two hundred and eleven. That one’s only used when I’m in trouble.

</details>

<details>
<summary><b>Signs it wasn’t an accident</b></summary>
<br>

I picked the number because it meant nothing at all. Having looked into it, I’d like to withdraw that remark.

**It scans.** “Seven” rhymes with “eleven”, the whole name is eleven syllables long, and its last word is “eleven”. Dante wrote the *Divine Comedy* in lines of exactly that length. I’m just saying.

**It’s balanced.** In binary it’s 16 ones and 16 zeros, so exactly half of me is nothing. I try not to take it personally.

**It’s an incantation.** Stored in a PC’s memory, my name is valid machine code, and its last act is to jump back to before it began. I haven’t dared run it.

```asm
0B 2F    or   ebp, [rdi]
71 E1    jno  $-29
```

</details>

<details>
<summary><b>Version history</b></summary>
<br>

| Version | Changes |
| :-- | :-- |
| 0.1 | Wrote some JavaScript. It worked first time, which I mistook for talent. |
| 0.2 | Deployed my first API. Nobody called. |
| 0.3 | Learned Python on a whim, during a brief YouTube marathon (strictly educational, of course). |
| 0.4 | Added PHP. No further comment. |
| 0.5 | Learned TypeScript, so that JavaScript could tell me I was wrong before I ran it. |
| 0.6 | Discovered C#, which has been doing that since 2002. Moved in. |
| 1.0 | Turned professional. Breaking change: the bugs now have users. |
| 1.5 | Moved to the cloud. Lovely views. You can see the bill from up here. |
| 2.0 | Started working with AI. One of us makes things up, and I have tests to find out which. |
| 2.1 | Took up game modding. See above, under zombies. |
| Next | Known issue: answers to a number. Closed as not planned. |

</details>

<details>
<summary><b>Infrequently asked questions</b></summary>
<br>

**Can I call you 378 for short?**<br>
No. That’s a different number.

**Is it a phone number?**<br>
No, and I’d like the voicemails to stop.

**Why “twelve eleven” and not “one two one one”?**<br>
Syntactic sugar.

**Where are you based?**<br>
Base 10, mostly.

**Do you know 3782291210?**<br>
We’re neighbours. We’ve never spoken.

**What do you have against 0, 4, 5 and 6?**<br>
They know why.

**Are you a robot?**<br>
I’ve ticked the box.

**Why not use a normal name?**<br>
I had one. We grew apart.

**What’s your real name?**<br>
You’re looking at it.

**Does anyone actually read this far?**<br>
You did. Hello.

</details>

<details>
<summary><b>What I work with</b></summary>
<br>

- **C# and .NET**, which are home. ASP.NET Core, Entity Framework and SignalR live here too.
- **SQL Server**, which I spend a surprising amount of time persuading to do less work. Also Redis, Cosmos DB, PostgreSQL and MongoDB.
- **Azure**, with the infrastructure in Bicep files, so nobody has to remember which buttons were clicked.
- **AI**, through the OpenAI and Anthropic APIs and Microsoft Foundry. Calling the model is the easy part.
- **TypeScript**, with React, Vue or Angular. I’ve also looked after Knockout.js in the wild, and I’m fine, thanks for asking.
- **Python and PHP**, when asked nicely.
- **C++**, for fun, which probably says a lot about me.

</details>
