## Revenues

1. From Google Drive, right-click the file you wish to import and select "Open With" > "Google Sheets":

  ![image](https://cloud.githubusercontent.com/assets/113896/9885609/e71d19fa-5b9a-11e5-9c04-27e089d5d197.png)

2. Wait for it to load, then select "File" > "Download as" > "Tab-separated values (.csv, current sheet)":

  ![image](https://cloud.githubusercontent.com/assets/113896/9885642/1bf34e42-5b9b-11e5-8401-14a9b9fc610a.png)

3. Overwrite the corresponding file in the [data/input/onrr directory](https://github.com/18F/doi-extractives-data/tree/master/data/input/onrr):

  * "Federal **Offshore** Accounting Year CYXX-CYXX [...].xlsx" goes to `offshore-revenues.tsv`
  * "Federal **Onshore** Accounting Year CYXX-CYXX [...].xlsx" goes to `county-revenues.tsv`

  If you run `git diff` now and see that the entire file has changed, you may need to fix the line endings in the resulting `.tsv` files, which you can do with `dos2unix`:

    ```sh
    # if you don't have dos2unix, install it with:
    brew install dos2unix
    # then, fix the files
    dos2unix input/onrr/*.tsv
    ```

4. Rebuild the data with:

  ```
  cd data
  make -B revenues
  ```

  If you get errors, ensure that the column names haven't changed since the previous version of the file(s). You should be able to `git diff <file>` and see if the first line has changed.

5. After the `make` process finishes, run `git diff` to see what's changed.

  * If nothing has, then your data was probably already up-to-date!
  * Otherwise, ensure that the output files (e.g. `output/national/revenues.tsv`) aren't empty.