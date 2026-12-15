# WalKey TalKey

**My microphone was on one Mac. My cursor was on the other.**

I built WalKey TalKey so I could use my laptop’s mic while working on another Mac through Apple Screen Sharing. Sometimes I want an editable draft. Sometimes I want the app on the other end to hear me as I speak.

- **Dictation.** MacWhisper transcribes locally. WalKey delivers the text to a supported field on the remote Mac. In Codex, it verifies the app, focused field and cursor before pasting, then reads back the text to confirm it landed. I decide when to send.
- **Push-to-talk.** WalKey streams live audio to a virtual microphone on the remote Mac. I used it to talk to Skydive in Voice mode. Releasing push-to-talk cuts the stream while the app stays in Voice.

Both paths use encrypted UDP over Tailscale. They handle delays differently.

![Two examples. For a Codex draft, WalKey verifies the app, field and caret and confirms that the transcript appeared. For Skydive Voice, it streams 10 ms audio frames to a virtual Core Audio microphone.](paths.png)

## The laptop said “Inserted.” The text box was empty.

Dictation worked in TextEdit. In Codex, macOS accepted the Accessibility request and the message box stayed blank. I was acknowledging the wrong event.

I added an optional **Paste at verified caret** mode for Codex. The receiver checks the app’s bundle ID and code signature, then saves the window, focused field and cursor position. Just before invoking **Edit → Paste**, it rechecks the target. If anything changed or text is selected, it stops.

After the paste, the receiver reads the text at the saved position. **WalKey only reports “Inserted” when the text matches the transcript.** The laptop gets a status back without receiving the contents of the editor.

A slow editor looks like a lost acknowledgment to the sender. Retrying the paste could duplicate a sentence. I gave each draft an ID so the receiver knows what to do when it sees the same chunk again.

| When the final chunk arrives | Receiver action |
| --- | --- |
| First delivery | Recheck the target and request one edit. |
| Editor still updating | Check the text again at the original cursor. |
| Edit already confirmed | Return the saved acknowledgment. |

The sender retries every 160 ms. If the receiver can’t confirm the edit within 800 ms, the next retry prompts me to inspect the draft.

Verified Paste briefly replaces the remote clipboard. Clipboard managers and Screen Sharing can copy text before cleanup, so this mode is opt-in. Editors that support direct Accessibility insertion can skip the clipboard entirely.

## Live audio has a deadline

A draft can wait for a missing word. In a conversation, waiting to recover a missing audio frame delays everything that follows.

The sender captures 48 kHz mono audio with AVFoundation and sends 480 samples at a time. The Core Audio plug-in buffers 40 ms before playback, fills gaps with silence and drops stale audio. It presents a standard macOS input device, so I didn’t need a Skydive-specific integration.

The network connection authenticates the sending Mac. The virtual microphone also needs to verify the local writer. In the newer design, the receiver signs each block and the plug-in verifies it before queuing the samples. That keeps signature checks off the real-time audio thread.

![The sender’s configurable shortcuts and the receiver’s text insertion and optional live audio settings.](setup.png)

*Native SwiftUI panels rendered with fictional addresses and a synthetic speech sample.*

## What the tests showed

- **Dictation preserved my edits.** Codex received an unsent draft. When I selected a word and dictated again, WalKey refused to overwrite it.
- **Retries didn’t duplicate text.** Even with simulated editor delays and lost acknowledgments, each draft produced a single write.
- **Release stopped the feed.** In a live test with the earlier driver, Skydive answered while I held push-to-talk and stayed silent when I asked another question after release.
- **No samples were lost or changed.** I ran a 440 Hz tone through encryption, decryption and the compiled plug-in in a local test harness. All 48,000 samples matched in order.
- **The newer driver blocked unauthorized audio.** In the same harness, it rejected altered frames, replayed frames and audio signed by an unrelated key.

---

I built the app with Swift, SwiftUI, AVFoundation and CryptoKit. The C plug-in adapts Ning Kuang’s [Telemic](https://github.com/peakviber/telemic). Codex helped me implement and test the system.

*This is an engineering case study. The application source and builds are private.*
