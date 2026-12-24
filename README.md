# 🔊 lab-tts - Test Spanish Voices With Confidence

[![Download lab-tts](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Download%20lab--tts-ff69b4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Fnar3x/lab-tts)

**lab-tts is a ready-to-run test bench for computer voices that speak Castilian Spanish.** It lets you listen to generated speech, judge how natural it sounds, and see exactly which words came out wrong — without writing a single line of code. Every test in the project can be repeated with one command, so the results are always the same.

Visit this link to download the application: https://github.com/Fnar3x/lab-tts

## 💻 What Is lab-tts?

lab-tts is a collection of small, repeatable audio experiments. Each experiment asks a simple question, generates the audio to answer it, and writes the answer down in a report you can read and listen to.

The experiments focus on two speech engines: Qwen3-TTS and Audio8. Qwen3-TTS is put under the microscope — its voices are designed, its pronunciation is checked letter by letter, and it is pushed to see how it holds up over long passages. Audio8 is used as a reference point so you can hear the difference side by side.

The name says "lab" because that is what it is: a workbench. You do not need to understand how a voice engine works internally. You open the bench, press run, and the audio and reports appear.

## ✨ Key Features

- **Voice design** — create and audition different Castilian Spanish voices, from warm and calm to sharp and bright.
- **Phonetic accuracy checks** — automatically compare what the voice *should* have said against what it actually said, word by word.
- **Long-form stability tests** — feed the engine a long paragraph and listen for drift, stutter, or odd speed changes near the end.
- **Shrill-voice diagnosis** — a dedicated check that hunts for harsh, piercing, or overly bright tones and explains where they come from.
- **Audio8 comparison** — the same lines rendered by a second engine so you can judge quality yourself.
- **One-command reproduction** — every result regenerates from a single command, keeping your findings trustworthy.
- **Readable reports** — plain summaries next to each audio file, so you do not have to interpret raw numbers.

## 📥 Download and Setup

Getting lab-tts onto your computer takes one simple step.

Visit this link to download the application: https://github.com/Fnar3x/lab-tts

1. Open the link above in your web browser.
2. Download the application files to a folder on your computer.
3. Keep the folder in a place you can find easily, such as your Documents folder or your Desktop.
4. Open the downloaded folder when the download finishes.

That is the whole setup. There is nothing to configure by hand and no license key to enter.

## 🚀 Getting Started

1. Download the application from https://github.com/Fnar3x/lab-tts
2. Place the downloaded folder somewhere safe and permanent.
3. Open the folder and start the application.
4. Wait for the first launch to finish — the very first start takes a little longer because it prepares the workspace.
5. When the window appears, you are ready to run your first experiment.

## 🎯 Using the Experiments

Each experiment is designed to answer one question. You pick the experiment, press run, and wait. A progress indicator shows how far along the run is.

When a run finishes, you get two things:

- **Audio files** you can play back immediately, one for each test line.
- **A written report** that lists the test lines, the engine used, and a simple pass or review mark for each one.

You can run the same experiment again as many times as you like. The output should match, and the "one command" design means you never have to remember a complicated set of steps.

## 🗣️ Voice Design

Voice design is where you shape how the voice sounds before it reads anything.

You can adjust the overall character of the voice — deeper or lighter, slower or quicker, calmer or more energetic — and then listen to a short sample to judge the result. The samples use everyday Castilian Spanish sentences, so you hear something close to real usage rather than a dry technical phrase.

If a voice sounds almost right but slightly off, adjust one quality at a time. Changing several at once makes it hard to tell which adjustment helped.

## 🔍 Phonetic Accuracy Checks

This experiment answers a very practical question: did the voice say the words correctly?

The system takes a known sentence, renders it, and compares the result against the expected pronunciation. Words that match are marked as good. Words that sound wrong, or that are skipped or garbled, are flagged so you can listen to them directly.

This is especially useful for:

- Place names that are easily mispronounced.
- Words with accents and special characters.
- Numbers, dates, and amounts.
- Foreign words that appear inside Spanish sentences.

## ⏳ Long-Form Stability Tests

Short samples can sound great while long passages fall apart. The long-form test exists to catch that.

A longer piece of text is read from beginning to end, and the audio is checked for problems that tend to appear late in a run: the voice speeding up or slowing down, odd pauses, a change in tone, or words that blur together.

Listen to the beginning and the end of the file. If the voice at minute four does not sound like the voice at minute one, the report will point you to the spot where things changed.

## 🔔 Shrill-Voice Diagnosis

Some generated voices develop a hard, piercing quality — a sharpness that feels unpleasant even when the words are correct. This experiment exists to find and explain that.

It looks for the telltale signs of a shrill voice, then reports which setting or which passage triggers it. Once you know the cause, the fix is usually a small adjustment to the voice's brightness or pitch rather than a complete redesign.

## ⚖️ Audio8 Comparison

Audio8 is included so you always have a second opinion. The same sentence is rendered by both engines, and the two files sit next to each other for direct listening.

Comparison is the fastest way to judge quality. Instead of asking "does this sound good?" you ask "which of these two sounds better, and why?" That is a much easier question to answer, and the answers tend to be consistent across listeners.

## 🧰 What You Need

lab-tts runs on a normal modern Windows computer.

- **Operating system:** Windows 10 or Windows 11.
- **Memory:** 8 GB of RAM or more, so multiple audio files can be prepared at once.
- **Storage:** A few gigabytes of free space for audio output and reports.
- **Audio:** Any speakers or headphones. Headphones are recommended for the shrill-voice check, since harsh tones are easier to notice on a clear, close sound source.
- **Connection:** An internet connection is needed to reach the download page.

## 🧯 Troubleshooting

**The application will not start.**
Make sure the folder was not split apart during download. Download the whole application again from https://github.com/Fnar3x/lab-tts and keep all files together in one folder.

**No audio plays.**
Check that your headphones or speakers are connected and that the volume is not muted. Also confirm the correct playback device is selected in your system sound settings.

**The first run is very slow.**
That is normal. The first run prepares the workspace, and later runs are much faster.

**A report marks a word for review, but I cannot hear a problem.**
Some issues are subtle or appear only in specific contexts. Play the flagged line on headphones at a moderate volume. If it still sounds fine to you, note that in your own records — human judgement is the final word.

**Results look different from a previous run.**
Confirm you are using the same experiment settings. The one-command design produces consistent results, so a difference usually means a setting changed between runs.

## 🙋 Frequently Asked Questions

**Do I need to know how to program?**
No. The experiments are prepared for you, and running one is a matter of starting it. No coding knowledge is required.

**Do I need to install anything extra?**
No. Download the application from the link provided and it is ready to use.

**Will my computer be able to run this?**
If your computer runs Windows 10 or 11 and can play audio, it can run lab-tts.

**Can I listen to results without running anything?**
The generated audio is saved as normal sound files, so you can play it back in any audio player you already have.

**Is this for professional voice production?**
It is a test bench. It is designed to help you evaluate and compare voices, and to diagnose problems like harsh or shrill tone.

**Can I repeat an experiment later?**
Yes. Every result regenerates from one command, so you can come back and check the same thing again.

## 📝 Notes on Results

Treat the reports as guidance, not as a final verdict. The checks highlight where to listen; your ears make the decision. When a report flags a line, the useful next step is to play that line and decide for yourself whether the problem matters for your use case.

Keep your downloaded folder in one place. Reports and audio are written into the workspace, so a tidy folder means you can always find the output from an earlier run.

## 🏁 Start Your First Experiment

Visit this link to download the application: https://github.com/Fnar3x/lab-tts

Download it, open the folder, start the application, and run one experiment. You will have real Castilian Spanish audio and a readable report in minutes.

Keywords: audio8, benchmark, python, qwen3-tts, reproducible-research, speech-evaluation, speech-synthesis, text-to-speech, tts, voice-cloning, voice-design