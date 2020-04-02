StreamFX supports Windows, Linux and Mac out of the box, but may not have all features available on non-Windows platforms. This is either due to the platform not supporting the feature or because no work has yet been invested into that feature on other platforms.

## Platform Feature Parity Table
<table>
    <thead>
        <tr>
            <th>Feature</th>
            <th>Part</th>
            <th>Windows</th>
            <th>Linux</th>
            <th>Mac</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2>FFmpeg Encoders</td>
            <td>Encoder</td>
            <td colspan=1>Yes</td>
            <td colspan=1>No</td>
            <td rowspan=2>Unknown</td>
        </tr>
        <tr>
            <td>Hardware Acceleration</td>
            <td>Yes</td>
            <td>No</td>
        </tr>
        <tr>
            <td colspan=2>Filter: Blur</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Filter: Color Grade</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Filter: Displacement Mapping</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Filter: Dynamic Mask</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Filter: Nvidia Face Tracking</td>
            <td>Yes</td>
            <td colspan=2>Unsupported</td>
        </tr>
        <tr>
            <td colspan=2>Filter: Signed Distance Field Effects</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Filter: Shader</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Filter: 3D Transform</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Source: Mirror</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Source: Shader</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Transition: Shader</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td colspan=2>Mipmapping</td>
            <td>Yes</td>
            <td colspan=2>No</td>
        </tr>
    </tbody>
</table>
