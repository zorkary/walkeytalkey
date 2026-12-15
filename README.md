# WalKey TalKey

**My microphone was on one Mac. My cursor was on the other.**

I built WalKey TalKey so I could use my laptop’s mic while working on another Mac through Apple Screen Sharing. Sometimes I want an editable draft. Sometimes I want the app on the other end to hear me as I speak.

- **Dictation.** MacWhisper transcribes locally. WalKey delivers an editable draft to the remote Mac. In Codex and Claude, it verifies the app, focused field and cursor before pasting, then reads back the text to confirm it landed. I decide when to send.
- **Push-to-talk.** WalKey streams audio to a virtual microphone on the remote Mac while I hold the shortcut. Releasing it cuts the feed without ending the listening app’s voice session.

Both paths use encrypted UDP over Tailscale. They handle delays differently.

![Dictation sends text to a verified field and confirms the draft. Push-to-talk streams 10 ms audio frames to a virtual microphone on the remote Mac.](paths.png)

## The laptop said “Inserted.” The text box was empty.

In Codex, macOS accepted the edit request, so WalKey reported success even though the box stayed blank. In Claude, the draft appeared, but WalKey told me it couldn’t verify the edit.

Both editors now use the same optional **Paste at verified caret** mode. The receiver checks the app’s bundle ID and code signature, then saves the window, focused field and cursor position. Just before invoking **Edit → Paste**, it rechecks the target. If anything changed or text is selected, it stops.

**WalKey reports “Inserted” only after it reads the edit back.** My first check expected the character count to grow by exactly the length of the transcript. Web editors can represent empty paragraphs differently after a paste. The receiver now checks the inserted range or compares the resulting draft with the one it expected, allowing for a trailing line break or a nonbreaking space. Only the status goes back to the laptop.

A slow editor looks like a lost acknowledgment to the sender. Retrying the paste could duplicate a sentence. I gave each draft an ID so the receiver knows what to do when it sees the same chunk again.

| When the final chunk arrives | Receiver action |
| --- | --- |
| First delivery | Recheck the target and request one edit. |
| Editor still updating | Check the text again at the original cursor. |
| Edit already confirmed | Return the saved acknowledgment. |

The receiver starts checking the edit after 40 ms. The sender retries every 160 ms. If the edit is still unconfirmed after 800 ms, the next retry prompts me to inspect the draft.

Verified Paste briefly replaces the remote clipboard. Clipboard managers and Screen Sharing can copy text before cleanup, so this mode is opt-in. Editors that support direct Accessibility insertion can skip the clipboard entirely.

## Live audio has a deadline

A draft can wait for a missing word. In a conversation, waiting to recover a missing audio frame delays everything that follows.

The sender captures 48 kHz mono audio with AVFoundation and sends 480 samples at a time. The Core Audio plug-in buffers 40 ms before playback, fills gaps with silence and drops stale audio. It presents a standard macOS input device, so the receiving app can use it like any other microphone.

The network connection authenticates the sending Mac. The virtual microphone also needs to verify the local writer. In the newer design, the receiver signs each block and the plug-in verifies it before queuing the samples. That keeps signature checks off the real-time audio thread.

![The sender’s configurable shortcuts and the receiver’s text insertion and optional live audio settings.](setup.png)

*Native SwiftUI panels rendered with fictional addresses and a synthetic speech sample.*

## What the tests showed

- **Dictation preserved my edits.** In both Codex and Claude, a single editable draft appeared and the sender confirmed it. Selecting a word blocked the next insertion and left the draft intact.
- **Retries didn’t duplicate text.** Even with simulated editor delays and lost acknowledgments, each draft produced a single write.
- **Releasing push-to-talk stopped the feed.** I tested the earlier driver with Skydive in Voice mode. It answered my first question and stayed silent when I asked another after release.
- **The test signal arrived intact.** I ran a 440 Hz tone through encryption, decryption and the compiled plug-in in a local harness. All 48,000 samples matched in order.
- **The installed driver rejected an unrelated writer.** After a restart, I verified that Core Audio no longer exposed the old unsigned input. The new driver refused a silent frame signed with a different key. The harness also tested tampered and replayed frames.

---

I built the app with Swift, SwiftUI, AVFoundation and CryptoKit. The C plug-in adapts Ning Kuang’s [Telemic](https://github.com/peakviber/telemic).

*This is an engineering case study. The application source and builds are private.*
