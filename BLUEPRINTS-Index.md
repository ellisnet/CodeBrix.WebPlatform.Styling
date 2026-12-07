# CodeBrix.WebPlatform.Styling Blueprints

This repository has no sample application of its own: the packaged Tailwind it provides reaches an application through the platform's build, and every sample application of the CodeBrix.WebPlatform family is styled with it.
So the blueprints for it - how-to recipes drawn from the sample applications,
each with the code and the file it came from - live in the CodeBrix.WebPlatform
repository, beside the applications that use it.

## Where the recipes are

- [BLUEPRINTS-StylingAndTheming.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StylingAndTheming.md) - writing `tailwind.css`, what the build does with it, class names the scanner can see, theme tokens, fonts, light and dark, the stylesheet under the security policy, and a theme shared by several applications
- [BLUEPRINTS-ProjectLayoutAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md) - how the packaged Tailwind arrives with the build program and its machine check, with nothing installed by hand

- [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Index.md) - the entry point to every CodeBrix.WebPlatform blueprint file, with the conventions the code blocks follow
- [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-NotYetCovered.md) - the options of the Styling add-in that no sample application sets, with the `AGENT-README.txt` section that documents each

The API itself - every type, option and message - is documented in this
repository's `AGENT-README.txt`, which also ships inside the package.
