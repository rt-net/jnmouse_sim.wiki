## Gazebo起動時に`Error in REST request`と出る

```txt
[Err] [REST.cc:205] Error in REST request

libcurl: (51) SSL: no alternative certificate subject name matches target host name 'api.ignitionfuel.org'
```

`~/.ignition/fuel/config.yaml`を以下のように修正することでこのエラーに対して対応ができます。

```diff
-    url: https://api.ignitionfuel.org
+    url: https://api.ignitionrobotics.org

```

以下のコマンドを実行すれば`~/.ignition/fuel/config.yaml`を修正できます。

```sh
$ sed -i -E 's/api\.ignitionfuel\.org/api.ignitionrobotics.org/g' ~/.ignition/fuel/config.yaml
```