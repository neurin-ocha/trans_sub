# Privacy policy

This covers the `trans-sub youtube` commands, which use YouTube API Services. The rest of `trans-sub` does not talk to Google.

By using the `youtube` commands you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms). Google's handling of data is described in the [Google Privacy Policy](http://www.google.com/policies/privacy).

## How it runs

`trans-sub` is a command-line tool that runs on your own computer with your own Google Cloud OAuth client. There is no `trans-sub` server, account, analytics or advertising.

## What it reads

With your permission, for the one video you name:

- its title, description, localizations, tags, category and default language,
- the list of its caption tracks (language, name and kind),
- YouTube's list of interface languages, to check language codes.

## What it writes

Only when you add `--apply`, and only what the plan listed:

- the title, description and localizations of that video (the other fields are sent back as they were read),
- caption tracks: new ones, or replacements,
- for `youtube upload`: a new video with its metadata, thumbnail and captions.

It deletes nothing on YouTube.

## Permission

It asks for one OAuth scope, `https://www.googleapis.com/auth/youtube.force-ssl`, which caption uploads require.

## What is stored

- The login token, in `youtube-token.json` in your user configuration folder (the path is in the [README](README.md#setup-once)). It stays on your computer. No cookies are set.
- The OAuth client file you created, where you put it.

Data read from YouTube is used to make the plan and the update, is shown in your terminal, and is not saved by the tool.

## Sharing

Data goes between your computer and Google only. It is not sent, sold or shown to anyone else.

## Revoking access and deleting data

Remove the app's access on the [Google security settings page](https://security.google.com/settings/security/permissions), then delete `youtube-token.json`. Nothing else holds your data.

## Contact

Questions and complaints: [open an issue](https://github.com/neurin-ocha/trans_sub/issues). Do not put tokens, client files or private data in an issue.
