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
            <td rowspan=5>FFmpeg Encoders</td>
            <td>Encoder</td>
            <td colspan=1>Yes</td>
            <td colspan=1>No</td>
            <td rowspan=5>Unknown</td>
        </tr>
        <tr>
            <td>Hardware Acceleration</td>
            <td>Yes</td>
            <td>No</td>
        </tr>
        <tr>
            <td>prores_aw</td>
            <td colspan=2 rowspan=3>Yes</td>
        </tr>
        <tr>
            <td>nvenc_h264</td>
        </tr>
        <tr>
            <td>nvenc_hevc</td>
        </tr>
        <tr>
            <td rowspan=6>Filter: Blur</td>
            <td>Filter</td>
            <td rowspan=6 colspan=3>Yes</td>
        </tr>
        <tr>
            <td>Box</td>
        </tr>
        <tr>
            <td>Linear Box</td>
        </tr>
        <tr>
            <td>Gaussian</td>
        </tr>
        <tr>
            <td>Linear Gaussian</td>
        </tr>
        <tr>
            <td>Dual Filtering</td>
        </tr>
        <tr>
            <td>Filter: Color Grade</td>
            <td>Filter</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td>Filter: Displacement Mapping</td>
            <td>Filter</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td>Filter: Dynamic Mask</td>
            <td>Filter</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td>Filter: Nvidia Face Tracking</td>
            <td>Filter</td>
            <td>Yes</td>
            <td colspan=2>Unsupported</td>
        </tr>
        <tr>
            <td>Filter: Signed Distance Field Effects</td>
            <td>Filter</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td>Filter: Shader</td>
            <td>Filter</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td rowspan=2>Filter: 3D Transform</td>
            <td>Filter</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td>Mipmapping</td>
            <td>Yes</td>
            <td colspan=2>No</td>
        </tr>
        <tr>
            <td>Source: Mirror</td>
            <td>Source</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td>Source: Shader</td>
            <td>Source</td>
            <td colspan=3>Yes</td>
        </tr>
        <tr>
            <td>Transition: Shader</td>
            <td>Transition</td>
            <td colspan=3>Yes</td>
        </tr>
    </tbody>
</table>
