<html><head></head><body><h1>Build</h1>
<p>DiskWiper is built into a standalone folder with <a href="https://nuitka.net">Nuitka</a>. Releases are built by GitHub Actions (see <a>Code signing policy</a>); this page describes a local build.</p>
<h2>Requirements</h2>
<ul>
<li>Windows 10/11, 64-bit</li>
<li>Python 3.12 (python.org installer, with "Add to PATH")</li>
<li>A C compiler: Visual Studio Build Tools (workload "Desktop development with C++") or MinGW64. Nuitka can download MinGW64 itself when you pass <code>--mingw64</code>.</li>
<li>Git</li>
</ul>
<h2>Prepare the sources</h2>
<pre><code>git clone https://github.com/AloneBown/DiskWiper.git
cd DiskWiper
python -m venv .venv
.venv\Scripts\activate
pip install nuitka zstandard ordered-set customtkinter pillow qrcode
</code></pre>
<p>The repository must contain these files next to <code>main.py</code>:</p>

Path | Purpose
-- | --
icon.ico | window and exe icon
smart_db.json | vendor SMART attribute database
smartctl/ | smartctl.exe, drivedb.h and smartmontools COPYING (GPL)


<h2>Result</h2>
<p>The build is in <code>build\main.dist\</code>. Run <code>build\main.dist\DiskWiper.exe</code> to test it on a real machine, then pack the folder:</p>
<pre><code>powershell Compress-Archive -Path build\main.dist\* -DestinationPath DiskWiper.zip
</code></pre>
<p>Ship the whole folder, the exe does not work without the files next to it.</p>
<h2>Troubleshooting</h2>
<ul>
<li><strong>SMART over USB does nothing in the build</strong> - check that <code>smartctl\smartctl.exe</code> exists inside the built folder. Nuitka's <code>--include-data-dir</code> does not copy executables, so <code>smartctl.exe</code> has to be added with <code>--include-data-files</code>.</li>
<li><strong><code>No tool module 'ilink' found</code> (SCons)</strong> - Nuitka found no C compiler. Install Visual Studio Build Tools or add <code>--mingw64</code>.</li>
<li><strong><code>^</code> is not recognized in PowerShell</strong> - put the whole command on one line.</li>
<li><strong>The exe starts and closes at once</strong> - run <code>python main.py</code> in an administrator console to see the traceback.</li>
<li><strong>Antivirus flags the exe</strong> - unsigned Nuitka builds are often flagged by heuristics. Check on VirusTotal and report a false positive to the vendor.</li>
<li><strong>A build is not reproducible on another PC</strong> - use the same Python and Nuitka versions as the CI workflow.</li>
</ul></body></html>