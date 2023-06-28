# ObjectAid UML Explorer

This tool generates class diagram from your source code. 

## Install ObjectAid UML Explorer on Eclipse

Please follow this guideline: https://stackoverflow.com/questions/71696763/how-to-install-objectaid-in-2022

## Sample Class Diagram

![objectaid-uml-class-diagram](https://i.postimg.cc/KcTrWyVw/dc.jpg)

## Tips

1. Download [xstream 1.4.18 jar](https://repo1.maven.org/maven2/com/thoughtworks/xstream/xstream/1.4.18/xstream-1.4.18.jar)

2. Locate `com.objectaid.uml_1.2.4.jar` and open it with (with zip tools of your choice)

3. Delete the existing `xstream-1.3.1.jar` file inside the lib directory. Add the `xstream-1.4.18.jar` to the lib directory. 

4. Open the `META-INF/MANIFEST.INF` and replace the line `lib/xstream-1.3.1.jar` with `/lib/xstream-1.4.18.jar`

5. Zip back the `com.objectaid.uml_1.2.4.jar` file. 

6. Install New Software on Eclipse (`Eclipse > Help > Install New Software`). Locate `ObjectAid` directory. 

7. Option: Add to your `eclipse.ini` the following vmargs: `--add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.text=ALL-UNNAMED --add-opens=java.desktop/java.awt.font=ALL-UNNAMED`

## How to generate class diagram

Simply drag-and-drop the package into ObjectAid workspace will generate the intended class diagram. 


# Useful References:

[1] [https://stackoverflow.com/questions/71696763/how-to-install-objectaid-in-2022](https://stackoverflow.com/questions/71696763/how-to-install-objectaid-in-2022)

[2] [https://stackoverflow.com/questions/68589918/objectaid-unhandled-event-loop-exception/70785096#70785096](https://stackoverflow.com/questions/68589918/objectaid-unhandled-event-loop-exception/70785096#70785096)

