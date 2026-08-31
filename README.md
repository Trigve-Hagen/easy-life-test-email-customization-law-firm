# Easy Life Test Email Customization — Law Firm

One real, standalone email content package for
[easy-life-test-email](https://github.com/Trigve-Hagen/easy-life-test-email),
themed as a small family law and estate planning practice — a complete,
filled-in manifest for the
[Easy Life Content Installer](https://github.com/Trigve-Hagen/easy-life-content-installer)
standard. Same real business as
[easy-life-test-customization-law-firm](https://github.com/Trigve-Hagen/easy-life-test-customization-law-firm)
(the website version), adapted to the email template's own, smaller set
of 13 real content slots.

`manifest.json` sits at the root of this repo, the same real convention
every other customization repo in this project uses.

Try installing it yourself:

```
git clone https://github.com/Trigve-Hagen/easy-life-content-installer
git clone https://github.com/Trigve-Hagen/easy-life-test-email
git clone https://github.com/Trigve-Hagen/easy-life-test-email-customization-law-firm

python3 easy-life-content-installer/content_installer.py install \
  easy-life-test-email \
  easy-life-test-email-customization-law-firm/manifest.json \
  -o law-firm-installed
```

## License

MIT — see `LICENSE`.
