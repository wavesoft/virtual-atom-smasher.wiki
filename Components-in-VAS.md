This document contains a list with all the UI components currently used in the Virtual Atom Smasher game.

## Screens

### screen.courseroom

<img src="https://raw.githubusercontent.com/wavesoft/virtual-atom-smasher/master/doc/Thumbnails/screen.courseroom.png" />

The screen shown to the user when (s)he selects to see a TootR course.

<table>
    <tr>
        <th>Name:</th>
        <td><code>screen.courseroom</code></td>
    </tr>
    <tr>
        <th>Base Class:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fcore%2Fjs%2Fbase%2Fcomponents.js#L368"
                >[vas/core/base/components]<strong>.CourseroomScene</strong></a>
            </code>
        </td>
    </tr>
    <tr>
        <th>Defined In:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fbasic%2Fjs%2Fcomponents%2Fscreen_courseroom.js"
                >vas/basic/js/<strong>components/screen_courseroom.js</strong></a>
            </code>
        </td>
    </tr>
    <tr>
        <th>CSS File:</th>
        <td>
            <code>
                 <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fbasic%2Fcss%2Fscreen-courseroom.less"
                >vas/basic/css/<strong>screen-courseroom.less</strong></a>
            </code>
        </td>
    </tr>
</table>

### screen.jobs

<img src="https://raw.githubusercontent.com/wavesoft/virtual-atom-smasher/master/doc/Thumbnails/screen.jobs.png" />

This screen is shown to the user when (s)he submits a job validation. It shows the status of the current simulation and provides the interface to stop or check it's status.

<table>
    <tr>
        <th>Name:</th>
        <td><code>screen.jobs</code></td>
    </tr>
    <tr>
        <th>Base Class:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fcore%2Fjs%2Fbase%2Fcomponent.js#L20"
                >[vas/core/base/component]<strong>.Component</strong></a>
            </code>
        </td>
    </tr>
    <tr>
        <th>Defined In:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fbasic%2Fjs%2Fcomponents%2Fscreen_jobs.js"
                >vas/basic/js/<strong>components/screen_jobs.js</strong></a>
            </code>
        </td>
    </tr>
    <tr>
        <th>CSS File:</th>
        <td>
            <code>vas/basic/css/
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fbasic%2Fcss%2Fscreen-jobs.less"
                ><strong>screen-jobs.less</strong></a>
            </code>
        </td>
    </tr>
</table>

### screen.login

<img src="https://raw.githubusercontent.com/wavesoft/virtual-atom-smasher/master/doc/Thumbnails/screen.login.png" />

This is the landing screen shown to the user when (s)he arrives in the game. From this screen (s)he should be able to log-in, create an account or reset his/her password.

<table>
    <tr>
        <th>Name:</th>
        <td><code>screen.login</code></td>
    </tr>
    <tr>
        <th>Base Class:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fcore%2Fjs%2Fbase%2Fcomponents.js#L199"
                >[vas/core/base/components]<strong>.LoginScreen</strong></a>
            </code>
        </td>
    </tr>
    <tr>
        <th>Defined In:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fbasic%2Fjs%2Fcomponents%2Fscreen_login.js"
                >vas/basic/js/<strong>components/screen_login.js</strong></a>
            </code>
        </td>
    </tr>
    <tr>
        <th>CSS File:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fbasic%2Fcss%2Fscreen-login.less"
                >vas/basic/css/<strong>screen-login.less</strong></a>
            </code>
        </td>
    </tr>
</table>

### screen.progress

<img src="https://raw.githubusercontent.com/wavesoft/virtual-atom-smasher/master/doc/Thumbnails/screen.progress.png" />

This is the splash screen shown during the game initialisation. It has a progress bar in the bottom that shows the current loading state.

<table>
    <tr>
        <th>Name:</th>
        <td><code>screen.progress</code></td>
    </tr>
    <tr>
        <th>Base Class:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fcore%2Fjs%2Fbase%2Fcomponents.js#L810"
                >[vas/core/base/components]<strong>.ProgressScreen</strong></a>
            </code>
        </td>
    </tr>
    <tr>
        <th>Defined In:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fbasic%2Fjs%2Fcomponents%2Fscreen_progress.js"
                >vas/basic/js/<strong>components/screen_progress.js</strong></a>
            </code>
        </td>
    </tr>
    <tr>
        <th>CSS File:</th>
        <td>
            <code>
                <a href="https://github.com/wavesoft/virtual-atom-smasher/blob/master/src%2Fmodules%2Fvas%2Fbasic%2Fcss%2Fscreen-progress.less"
                >vas/basic/css/<strong>screen-progress.less</strong></a>
            </code>
        </td>
    </tr>
</table>
