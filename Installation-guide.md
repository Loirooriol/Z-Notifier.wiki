You can use Z-Notifier on Firefox 57+ (also known as Firefox Quantum), but you will need to do some tweaks first.

1. Install [Firefox Developer Edition](https://www.mozilla.org/ca/firefox/channel/desktop/#developer) (or [Nightly](https://www.mozilla.org/firefox/channel/desktop/#nightly), less recommended).

    This is necessary because normal Firefox does not allow you to change some preferences.

    **Warning**: Developer Edition and Nightly are less stable. Use at own risk. I won't be responsible if your Firefox profile is damaged.

2. Go to `about:config`. This is an internal Firefox page where you can change advances preferences.

    ![about-config](https://user-images.githubusercontent.com/7477678/36614329-97e8a12c-18dc-11e8-8405-8e8e0139930f.png)

3. If there is a warning, click "I accept the risk!"
4. Use the search bar to find the following preferences. Then use right click or double click to toggle them to the desired value.

    ![about-config-pref](https://user-images.githubusercontent.com/7477678/36614570-7519d34a-18dd-11e8-9981-a7aca94994b3.png)

    The list of preferences and their desired values is:

    - `extensions.legacy.enabled` = `true`

       Allows Firefox to install legacy extensions, like Z-Notifier.

    - `extensions.allow-non-mpc-extensions` = `true`

       Allows extensions not compatible with multi-process, like Z-Notifier.

    - `xpinstall.signatures.required` = `false`

       Allows unsigned add-ons. Required because Mozilla no longer signs legacy extensions.

    - `browser.tabs.remote.autostart` = `false`

       Disables multi-process. Currently Z-Notifier is not compatible with that.

    See https://wiki.mozilla.org/Add-ons/Firefox57 for more information.

5. Go to https://github.com/Loirooriol/Z-Notifier/releases and click Znotifier.xpi

    ![github](https://user-images.githubusercontent.com/7477678/36614836-48776090-18de-11e8-8b13-c920b8866f30.png)

6. You may need to allow Firefox to install an extension from github:

    ![github-install](https://user-images.githubusercontent.com/7477678/36614877-6cd3011a-18de-11e8-9646-1c9dd933a0bd.png)

7. Click "Add" to install the extension

    ![github-install-2](https://user-images.githubusercontent.com/7477678/36614879-6e4faca0-18de-11e8-8de0-4cc89ddc8df8.png)

8. You don't need to restart immediately, but you won't be able to use Z-Notifier until you do it.

    ![github-restart](https://user-images.githubusercontent.com/7477678/36614880-6f7e5914-18de-11e8-8e8c-3b441c8c1ddf.png)