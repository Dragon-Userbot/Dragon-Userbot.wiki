<div>
<h1>Dragon-Userbot Installation Guide</h1>
<h3>•<a href='https://github.com/Dragon-Userbot/Dragon-Userbot/wiki/Installation/_edit#installing-on-windows'>
        Installing on Windows
    </a><br>
    •
    <a href='https://github.com/Dragon-Userbot/Dragon-Userbot/wiki/Installation/_edit#bot-installation-not-final-the-version'>
        Installing on Linux
    </a><br>
    •
    <a href='https://github.com/Dragon-Userbot/Dragon-Userbot/wiki/Installation/_edit#installing-on-vps-aws'>
        Installing on VPS (Amazon Web Services)
    </a><br>
</h3>
</div>

<div>
<h2>Installing on Windows</h2>
    <p><b>For a Windows installation you will need to install WSL</b></p>
        <div class="ql-editor" contenteditable="false" dir="auto">
    <h3 data-placeholder="Title" data-label="Title">Download the Windows Subsystem for Linux distribution packages manually.</h3>
    <address data-placeholder="Your name" data-label="Author">made by @Yahikoro</address>
    <h3>
        Download the Windows Subsystem for Linux distribution packages manually(Read the manual before doing anything).
    </h3>
    <blockquote>
        There are several scenarios where you might not be able (or want to) install <strong>WSL Linux </strong>distributions through the
        <a href="https://www.microsoft.com/ru-tj/store/b/home" target="_blank"><strong>Microsoft Store</strong></a>. Specifically, you might be using <strong>Windows Server</strong> or a Long Term Servicing (<strong>LTSC</strong>) version
        of the desktop <strong>OS</strong> that does not support the<strong> Microsoft Store</strong>, or your corporate network policies and / or administrators that prohibit the use of the <strong>Microsoft Store</strong> in your
        environment.
    </blockquote>
    <blockquote>In these cases, when <strong>WSL</strong> itself is available, how do you download and install <strong>Linux</strong> distributions in <strong>WSL</strong> if you don't have access to the store?</blockquote>
    <blockquote>
        if a store link is available: <a href="https://www.microsoft.com/en-us/p/ubuntu-2004-lts/9n6svws3rx71#activetab=pivot:overviewtab" target="_blank"><strong>link</strong></a>
    </blockquote>
    <blockquote>
        //Note. Command line shell environments including <strong>Cmd</strong>, <strong>PowerShell</strong>, and <strong>Linux / WSL</strong> distributions cannot run in <strong>Windows 10 S Mode</strong>. This limitation exists to ensure
        the integrity and security goals that <strong>S Mode</strong> provides: Read this <a href="https://devblogs.microsoft.com/commandline/will-linux-distros-run-on-windows-10-s/" target="_blank"><strong>post</strong></a>
        <strong> </strong>for more information.
    </blockquote>
    <h3 id="Downloading-distributions.">Downloading distributions.</h3>
    <blockquote>If the <strong>Microsoft Store</strong> app is still not available, you can download and manually install Linux distributions by clicking the following links:</blockquote>
    <blockquote>
        Here is the <a href="https://aka.ms/wsl-ubuntu-1804" target="_blank"><strong>link</strong></a><strong> </strong>in the word Ubuntu 18.04(better)
    </blockquote>
    <blockquote>
        Here is the <a href="https://aka.ms/wsl-ubuntu-1804-arm" target="_blank"><strong>link</strong></a> in the word Ubuntu 18.04 ARM
    </blockquote>
    <blockquote>
        This will cause <strong>&lt;distro&gt;.appx</strong> to download packages to the folder of your choice. Follow the installation instructions (section Installing Your Distribution) to install the downloaded distributions.
    </blockquote>
    <h3 id="Downloading-distributions-via-the-command-line.">Downloading distributions via the command line.</h3>
    <blockquote>Optionally, you can also download your preferred distribution via the command line:</blockquote>
    <h3 id="Download-with-PowerShell:">Download with <a href="https://www.microsoft.com/en-us/p/powershell/9mz1snwt0n5d?activetab=pivot:overviewtab" target="_blank">PowerShell</a>:</h3>
    <blockquote>
        To download distributions using<strong> PowerShell</strong>, use the
        <a href="https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest?view=powershell-7.1" target="_blank"><strong>Invoke-WebRequest</strong></a> cmdlet . Here is a sample instruction for
        downloading Ubuntu 16.04.
    </blockquote>
    <p><strong>PowerShell</strong>:</p>
    <p><strong><code>Invoke-WebRequest -Uri https://aka.ms/wsl-ubuntu-1604 -OutFile Ubuntu.appx -UseBasicParsing</code></strong></p>
    <blockquote>//Note. If loading takes a long time, disable the progress bar by setting <strong>$ProgressPreference = 'SilentlyContinue'</strong></blockquote>
    <h3 id="Download-with-curl.">Download with curl.</h3>
    <blockquote>
        Windows 10 Spring 2018 Update (or later) includes the popular <a href="https://curl.se/" target="_blank"><strong>curl </strong></a>command line utility with which you can invoke web requests (such as
        <strong>HTTP GET, POST, PUT commands</strong>, etc.) From the command line. You can use curl.exe to download the above distributions:
    </blockquote>
    <code>curl.exe -L -o ubuntu-1604.appx https://aka.ms/wsl-ubuntu-1604</code></strong>
    <blockquote>
        &nbsp;The above example curl.exe is executed (not just <strong>curl</strong>) to ensure that the real curl executable is called in <strong>PowerShell</strong> and not the<strong> PowerShell curl </strong>alias for
        I<strong>nvoke-WebRequest</strong>.
    </blockquote>
    <blockquote>//Note. Using <strong>curl</strong> may be preferable if you need to call download<strong> / script</strong> steps using <strong>Cmd shell</strong> and / or <strong>.bat</strong> / <strong>.cmdscripts</strong>.</blockquote>
    <h3 id="Installing-your-distribution.">Installing your distribution.</h3>
    <blockquote>
        If you are using <strong>Windows 10</strong>, you can install your distribution using <strong>PowerShell</strong>. Just navigate to the folder containing the distribution downloaded from above and in that directory run the following
        command, where<strong> app_name</strong> is the name of your distribution <strong>.appx file</strong>.
    </blockquote>
    <p><strong>Powershell</strong>:</p>
    <p><strong><code>Add-AppxPackage.\ App_name.appx</code></strong></p>
    <blockquote>
        If you are using a Windows server or are having problems running the above command, you can find alternative installation instructions on the Windows Server documentation page to install the <strong>.appx file </strong>by changing
        it to a <strong>zip-file</strong>.
    </blockquote>
    <h3 id="Remember:">Remember:</h3>
    <figure contenteditable="false">
        <div class="figure_wrapper"><img src="https://telegra.ph/file/2ae6137d49cc28dc20a93.png" /></div>
        <span class="cursor_wrapper" contenteditable="true"></span>
        <figcaption class="editable_text" data-placeholder="Caption (optional)">1 .</figcaption>
    </figure>
    <figure contenteditable="false">
        <div class="figure_wrapper"><img src="https://telegra.ph/file/f20c3897467217ceea6b6.png" /></div>
        <span class="cursor_wrapper" contenteditable="true"></span>
        <figcaption class="editable_text" data-placeholder="Caption (optional)">2.</figcaption>
    </figure>
    <figure contenteditable="false">
        <div class="figure_wrapper"><img src="https://telegra.ph/file/22dba7bd83b67f27c64e9.png" /></div>
        <span class="cursor_wrapper" contenteditable="true"></span>
        <figcaption class="editable_text" data-placeholder="Caption (optional)">3.</figcaption>
    </figure>
    <figure contenteditable="false">
        <div class="figure_wrapper"><img src="https://telegra.ph/file/d1db9d81ccda3fc3fc703.png" /></div>
        <span class="cursor_wrapper" contenteditable="true"></span>
        <figcaption class="editable_text" data-placeholder="Caption (optional)">4.</figcaption>
    </figure>
    <figure contenteditable="false">
        <div class="figure_wrapper"><img src="https://telegra.ph/file/9ee1aeaefc3e42664f9fa.png" /></div>
        <span class="cursor_wrapper" contenteditable="true"></span>
        <figcaption class="editable_text" data-placeholder="Caption (optional)">5.(turn on)</figcaption>
    </figure>
    <p>6. restart pc.</p>
    <figure contenteditable="false">
        <div class="figure_wrapper"><img src="https://telegra.ph/file/bdeec4526343e2422e2e1.png" /></div>
        <span class="cursor_wrapper" contenteditable="true"></span>
        <figcaption class="editable_text" data-placeholder="Caption (optional)">7 launch Ubuntu and wait. download should pass:</figcaption>
    </figure>
    <p>8. Make the username. The best is to write User and the system will skip.</p>
    <p>9. Next is password.</p>
    <p>10. Everything is ready and now you have an Ubuntu Linux distribution.</p>
    <h3 id="//Some-important-INFO.">//Some important INFO.</h3>
    <h3 id="Update-and-update-packages.">Update and update packages.</h3>
    <blockquote>
        Most distributions ship with an empty or minimal package directory. We recommend that you regularly update your package catalog and update installed packages using your distribution's preferred package manager. For Debian
        <strong>/ Ubuntu </strong>use <strong>apt</strong>:
    </blockquote>
    <p><strong>Bash</strong></p>
    <p><strong>sudo apt update &amp;&amp; sudo apt upgrade</strong></p>
    <blockquote><strong>Windows</strong> does not automatically update your <strong>Linux</strong> distributions. This is a task that most <strong>Linux</strong> users choose to do on their own.</blockquote>
    <h3 id="How-to-reset-Linux-password:">How to reset Linux password:</h3>
    <blockquote>To change your <strong>password</strong>, open your <strong>Linux distribution</strong> (e.g. <strong>Ubuntu</strong>) and enter the command:<strong> passwd</strong></blockquote>
    <blockquote>You will be prompted to enter your current password, then you will be prompted to enter a new password, and then confirm the new password.</blockquote>
    <h3 id="Forgot-your-password.">Forgot your password.</h3>
    <blockquote>If you have forgotten the <strong>password</strong> for your Linux distribution:</blockquote>
    <blockquote>1 close <strong>PowerShell</strong> and enter the <strong>root </strong>of your default<strong> WSL</strong> distribution using the command: <strong>wsl -u root</strong></blockquote>
    <blockquote>// u need to update a forgotten password in a distro that is not your default, use the command : <strong>wsl -d Debian -u root</strong> and replace <strong>Debian</strong> with the name of your target distro.</blockquote>
    <blockquote>
        2 Once your <strong>WSL</strong> distribution has been opened at the root level inside PowerShell, you can use this command to update your password: <strong>passwd &lt;WSLUsername&gt;</strong> where
        <strong>&lt;WSLUsername&gt;</strong> is the <strong>username</strong> of the DISTRO account whose <strong>password </strong>you forgot.
    </blockquote>
    <blockquote>
        You will be prompted for <strong>a new UNIX password </strong>and then confirm it. Once you are informed that the password has been updated successfully, close the <strong>WSL</strong> inside <strong>PowerShell </strong>with the
        command: <strong>exit //</strong>
    </blockquote>



<h2>Installing on VPS (AWS)</h2>
    <p>Installing the userbot.</p>
    <h3">Bot installation (not final the version).</h3>
    <p>Before the installation, you must enter:</p>
    <p><strong><code>sudo apt install python3-pip</code></strong></p>
    <h3>After:</h3>
    <p><strong><code>sudo apt install libjpeg-turbo</code></strong></p>
    <p><strong><code>pip3 install wheel</code></strong></p>
    <p><strong><code>pkg install libjpeg-turbo</code></strong></p>
    <p><strong><code>sudo apt update</code></strong></p>
    <p><strong><code>sudo apt install ffmpeg</code></strong></p>
    <p><strong><code>git clone https://github.com/Dragon-Userbot/Dragon-Userbot.git</code></strong></p>
    <p><strong><code>cd Dragon-Userbot/</code></strong></p>
    <p><strong><code>pip3 install -r requirements.txt</code></strong></p>
    <p><strong><code>python3 main.py</code></strong></p>
    <p><strong><code>.help </code></strong>(in Telegram)</p>
    <h3 id="Start:">Start:</h3>
    <p><strong><code>cd Dragon-Userbot/</code></strong></p>
    <p><strong><code>python3 main.py</code></strong></p>
    <p><br /></p>
    <p>If you need some help or can't install, please contact our support chat:</p>
    <b>
    <p><a href="https://t.me/Dragon_Userbot_chat" target="_blank">RU chat</a></p>
    <p><a href="https://t.me/Dragon_Userbot_chat_en" target="_blank">EN chat</a></p>
    <p><a href="http://t.me/Dragon_Userbot" target="_blank">Official channel</a></p>
    </b>

