# Galaxy Duo

A single Windows launcher for two-player Practice at 60 Hz.

**[Download GalaxyDuo.exe](https://github.com/M3ntallyt/Galaxy-Duo/releases/latest/download/GalaxyDuo.exe)**

Both players use the same EXE. Each PC needs Windows 10 or 11 x64, .NET Framework 4.8, a compatible graphics driver, and an existing compatible **SB4W01 Practice 60 Hz** installation. Keep at least 2 GB free for the local game copy. The download includes no game, save, or emulator.

## Play together

1. Open **GalaxyDuo.exe** on each PC. If prompted, browse to the existing Practice folder containing `Speel.exe` or the `taiwan` folder. You can also drag the folder onto the window.
2. On the PC reachable by the other player, select **Host**. Choose **P2** to start as Luma or **P1** to start as Mario. Leave **Input buffer** on **Adaptive**.
3. On the other PC, select **Join**, pick the other player number and enter the host address. Both PCs must use the same UDP port. The default is **2626**. The host needs to be reachable at that port.
4. Once the lobby shows **Match**, both players select **Ready**. The host clicks **Launch Co-Op**. Both players use the host's online save for the session.

## Controls

- **Wii Remote + Nunchuk** uses one local Remote per PC. Turn on Bluetooth, attach the Nunchuk, click **Connect** and hold **1 + 2** when prompted. If you see **Old pairing** and the lights go out, **Repair** asks before removing that disconnected entry. You can also press **1 + 2** after the game loads. Use a powered sensor bar for pointing.
- **Swap roles** with both Nunchuks attached. The player controlling Mario opens Practice with **Minus**. From the first tab, press **Left** to reach **P1/P2**. Choose **SWAP** and press **A**. Choose **NORMAL** to switch back. Player numbers and the network host stay the same.
- **Fullscreen** can be changed with **F11** on either PC or **TOGGLE FULLSCREEN** in Practice on the PC controlling Mario.

## Updates

Open **Updates → Check for updates**. If a newer version is available, choose **Install update** to verify it and restart Duo. Checks are manual. Both players should run the same version.

An adaptive buffer helps with uneven connections. Actual frame rate and input delay depend on both PCs, the controllers and the network.
