Sometimes new features are added in Tint in the `develop` branch, and there may be time to have them in the stable version.

If you want to try the last version of the tool, you should run the following commands:
```
mkdir tint-develop
cd tint-develop
git clone https://github.com/fbk/utils
cd utils
git checkout develop
mvn clean install
cd ..
git clone https://github.com/dhfbk/tint
cd tint
git checkout develop
mvn clean package -Pcomplete
```

You'll find the file `tint-runner-[version]-bin.tar.gz` in the `tint-runner/target` folder.