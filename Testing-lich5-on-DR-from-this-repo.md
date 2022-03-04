[Download the lich5 installer](https://bit.ly/WinLich5)

[Download the zip of the testing branch here.](https://codeload.github.com/MahtraDR/lich-5/zip/refs/heads/staging_dr_initial_merge)

unzip the testing zip, and copy those files over the lich installer's files. 

Just for this test, create an empty `custom` folder inside the scripts folder before moving to the next step.

Double click lich.rbw to launch it, login to the game as you normally would. Ideally you notice no functional difference at this stage.

Once in-game.

`;repos download dependency`

`;dependency install` - the usual process, it'll be slow, wait till it finishes. Note: Throughout this whole test, we should be on lich version 5.3.2.

`;autostart add --global dependency` - It's unclear to me if we need this, I think the previous step sets this. Can someone please confirm?

From here, everything should be the same. Test stuff, break stuff if you can. Consider running `;setupaliases` etc...

Copy over your yamls, run as you normally would. I'm running all mine in this environment, with t2, full setups.

Note: When this is merged into lich5, the plan is that it will have dependency, and autostart it when it detects the game instance is DR.

We seem to have three scripts that use gtk:
```
kill-counter.lic
performance-monitor.lic
status-monitor.lic
```

kill-counter seems to work as is, no changes needed, the other two are iffy.