**AviumUI 16.2.3 merge regression test**

- [x] Status bar battery icon toggle (pass)
- [x] GMS enablement (pass)
- [ ] UDFPS icon (fail)
- [x] App launch gating fix (pass)
- [*] Folder & icon drag blur (partial)
  - [ ] Blur jump: Enter folder while dragging icon
  - [ ] Blur jump: Launch app when in app drawer
- [x] App drawer launch -> exit blur (pass)

**2027.01 pending issues**

- [*] Launcher3: Side-scroll quick launch is very hard to trigger, and when triggered from the left side,
  the quick launch panel occasionally appears on the right side.
- [*] Launcher3: Need to fully audit background blur things in Launcher3, ensuring only one arbiter shall write
  directly to the background blur strength.
- [*] Launcher3: The live thumbnail may remain on the display after entering recents from an app via gesture and
  immediately going back to launcher by swiping up again.
- [*] Screen recorder: Display frame rate is very low and latency is high when screen-recording, while the
  recorded video itself is smooth (indicating that this is probably not just a performance issue).
- [*] UX problem: Earphones and integrated speakers are forced to use the same ringtone, alarms, etc. volume.

