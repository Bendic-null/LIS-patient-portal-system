# LIS Patient Portal

A read-only English and Bisaya mobile demo using fictional laboratory reports. No database, SMS, camera or API credentials are required.

## Live preview in VS Code

Open **lis_patient_mobile** as the workspace folder. Use Python 3.13. In the VS Code PowerShell terminal, run the following commands for a fresh installation.

```powershell
py -3.13 -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\venv\Scripts\flet.exe run -d main.py
```

After installing the Windows environment, use **Ctrl+Shift+B** to launch the preview. The default build task runs the last command. Save any project Python module to reload. Stop with Ctrl+C. With an activated environment, `flet run main.py` watches the entry file.

On macOS or Linux, use the following commands.

```sh
python3.13 -m venv venv
venv/bin/python -m pip install -r requirements-dev.txt
venv/bin/flet run -d main.py
```

The desktop app lays out a **390 × 844** logical viewport. On smaller displays it scales down to fit the window. Flet 1.1.4 with its desktop and CLI extras is the only direct dependency. See [Flet hot reload](https://flet.dev/docs/cli/flet-run/).

## Static web build

From `lis_patient_mobile/`, activate the environment above with `.\venv\Scripts\Activate.ps1` on Windows or `source venv/bin/activate` on macOS or Linux. Run the same tests and build as GitHub Actions.

```text
python -m unittest -v
flet build web --yes --base-url /LIS-patient-portal-system/ --route-url-strategy hash --exclude screenshots test_portal.py README.md requirements-dev.txt
```

The first build can download the matching Flutter SDK. Check `build/web/index.html` for the project base path. Publish the contents of `build/web/` through the Pages workflow. Do not commit the output.

On Windows, Flutter may ask for symlink support while it prepares desktop plugins. If this happens, use a fresh PowerShell terminal in the app folder after the SDK has downloaded. For a web-only retry with the Flutter version bundled by Flet 1.1.4, run these commands. Close that terminal afterward to discard the environment overrides.

```powershell
$env:Path = "$env:USERPROFILE\flutter\3.47.9\bin;$env:Path"
$env:APPDATA = (New-Item -ItemType Directory -Force -Path "$env:TEMP\lis-pages-flutter-web").FullName
$env:FLUTTER_WINDOWS = "false"
$env:FLUTTER_LINUX = "false"
.\venv\Scripts\flet.exe build web --yes --base-url /LIS-patient-portal-system/ --route-url-strategy hash --exclude screenshots test_portal.py README.md requirements-dev.txt
```

`requirements.txt` pins the browser runtime to Flet 1.1.4. The CLI and desktop client belong in `requirements-dev.txt`. The static site uses Pyodide to run Python in the browser, so all bundled data is public. Keep only fictional samples in the project.

## Try both reports

| Registration | Birth year | What to expect |
|---|---|---|
| 1001 | 1997 | Released CBC, 13 results, 2 low and 1 high |
| 1002 | 1992 | Processing sample with an estimated release and no results |

Tap either demo row to fill the fields. **Scan Lab Report QR (Demo)** fills 1001 without opening the camera or submitting the form. Tap **View report**. Use **Status**, **Results** and **Guidance**, switch languages in the header, or sign out with the exit icon. Dates reflect the sample reports. Collection and receipt for 1001 have no supplied time.

[Login](screenshots/login.png) · [Status](screenshots/status.png) · [Flagged results in Bisaya](screenshots/bisaya.png) · [Guidance](screenshots/english-guide.png) · [Processing](screenshots/processing.png)

## Scope and checks

Registration and year simulate verification only. Use fictional data exclusively. The final diagnosis must be confirmed by the attending physician. The bilingual wording is a draft for clinical, language and ethics review. No committee approval of this exact text is asserted.

The lab’s supplied values, flags and units are preserved. General explanations draw on MedlinePlus on [white cell differentials](https://medlineplus.gov/ency/article/003657.htm) and [red blood cell indices](https://medlineplus.gov/lab-tests/red-blood-cell-rbc-indices/). These links are for reviewers. The app does not fetch them.

`mock_data.lookup()` returns an immutable report and removes unreleased values. A future REST service must authenticate the patient and enforce ownership, consent and release checks on the server. Run `.\venv\Scripts\python.exe -m unittest -v` on Windows or `venv/bin/python -m unittest -v` on macOS or Linux.
