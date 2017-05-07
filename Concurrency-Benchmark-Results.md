## Environment Information

| Description | Value |
|---|---|
| Date | May 6, 2017 |
| Methodology | Run 3 iterations of each test and take the fastest time. Max Pool Size=1000 |
| Hardware | Intel i5-6600K (4 cores), 32GB RAM |
| Framework | .NET Core 1.1.1, Ubuntu 17.04 x64 |
| MySQL Version | 5.7.18 |
| Test Script Commit | [f74333fb](https://github.com/mysql-net/MySqlConnector/blob/f74333fb5533e8e8b673b3a6e7f2ad56d0e327df/tests/MySqlConnector.Performance/Commands/CommandRunner.cs) |
| MySqlConnector Version | 0.19.2 |
| MySql.Data Version | 7.0.7-m61 |

## Results

All test values are in Seconds.

<table>
<tr><th></th><th colspan="3">10 Concurrent Connections</th><th colspan="3">100 Concurrent Connections</th><th colspan="3">1000 Concurrent Connections</th></tr>
<tr><td></td><td>MySqlConnector</td><td>MySql.Data</td><td>Speedup</td><td>MySqlConnector</td><td>MySql.Data</td><td>Speedup</td><td>MySqlConnector</td><td>MySql.Data</td><td>Speedup</td></tr>
<tr><td>1x Insert</td><td>0.010</td><td>0.060</td><td>488.92%</td><td>0.020</td><td>0.605</td><td>2948.25%</td><td>0.258</td><td>5.868</td><td>2177.99%</td></tr>
<tr><td>10x Insert</td><td>0.104</td><td>0.522</td><td>404.15%</td><td>0.241</td><td>5.040</td><td>1988.08%</td><td>1.548</td><td>52.609</td><td>3299.61%</td></tr>
<tr><td>100x Insert</td><td>1.055</td><td>5.278</td><td>400.48%</td><td>1.726</td><td>50.797</td><td>2843.12%</td><td>15.052</td><td>503.125</td><td>3242.66%</td></tr>
<tr><td>1x Select</td><td>0.006</td><td>0.010</td><td>71.86%</td><td>0.026</td><td>0.016</td><td>-38.34%</td><td>0.350</td><td>0.178</td><td>-49.05%</td></tr>
<tr><td>10x Select</td><td>0.025</td><td>0.010</td><td>-59.59%</td><td>0.070</td><td>0.110</td><td>56.00%</td><td>0.438</td><td>1.101</td><td>151.53%</td></tr>
<tr><td>100x Select</td><td>0.170</td><td>0.102</td><td>-39.91%</td><td>0.450</td><td>0.986</td><td>119.12%</td><td>3.778</td><td>9.682</td><td>156.29%</td></tr>
<tr><td>1x Sleep</td><td>0.003</td><td>0.015</td><td>442.60%</td><td>0.016</td><td>0.199</td><td>1139.44%</td><td>0.194</td><td>2.066</td><td>966.18%</td></tr>
<tr><td>10x Sleep</td><td>0.026</td><td>0.169</td><td>545.95%</td><td>0.061</td><td>1.667</td><td>2637.21%</td><td>0.355</td><td>16.681</td><td>4597.71%</td></tr>
<tr><td>100x Sleep</td><td>0.340</td><td>1.590</td><td>367.62%</td><td>0.465</td><td>14.730</td><td>3067.15%</td><td>2.416</td><td>159.631</td><td>6506.36%</td></tr>
</table>