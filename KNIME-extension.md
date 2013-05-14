## Quick installation guide
1. Clone repository with `git clone https://github.com/joaquinvanschoren/OpenML.git`
2. Download the [KNIME SDK](http://knime.org/downloads/overview) (at the buttom)
3. Unzip and start `eclipse`
4. `File` -> `Import` -> `Existing Projects into Workspace` and select the `Knime/org.openml.knime` folder
5. Install the file handling plugin with `Help` -> `Install New Software` -> `KNIME Labs Extensions` -> `KNIME File Handling Nodes`
6. Create a new [Runtime Configuration](http://tech.knime.org/developer/documentation/wizard) (at the bottom) and run it
7. In KNIME: `File` -> `Import KNIME workflow` -> `Select archive file` and select the `Knime/org.openml.knime/templates/OpenMLTemplate.zip` file

See [KNIME developer guide](http://tech.knime.org/developer-guide) on how to further develop the extension.

**Note:** The current implementation is out of date and does not work