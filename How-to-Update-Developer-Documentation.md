## Updating Developer Documentation

All changes to the developer documentation are managed through the **GitHub Wiki**.  
There are three common scenarios:

- **Editing an existing page**
  - Make your changes directly in the [Wiki page](https://github.com/DUNE-DAQ/drunc/wiki).  
  - Updates will automatically appear in the [GitHub Pages documentation](https://dune-daq.github.io/drunc/).  
  - The documentation site is rebuilt every **Saturday** via a [CI workflow](https://github.com/DUNE-DAQ/drunc/actions/workflows/pages/pages-build-deployment).

- **Adding a new page**
  - Use the **“New Page”** option in the GitHub Wiki to create your page.  
  - Once that is done, add the page to the **Wiki Sidebar** by editing the `Sidebar.md` [file](https://github.com/DUNE-DAQ/drunc/wiki/_Sidebar/_edit).  
  - Ensure the sidebar entry correctly links to your new Wiki page.

- **Removing a page**
  - Delete the page from the Wiki.  
  - Remove any references to it in the `Sidebar` or elsewhere in the Wiki.

---

**Important:**  
If a Wiki page is not linked in the `Sidebar`, it will not appear in the published documentation.

---

## Automatic Updates & Link Checks
- The documentation site updates automatically every **Saturday**.  
- During each update, the CI workflow checks for broken links.  
- If broken links are found, the workflow will **fail** (but the documentation will still be published).  

## Triggering Manual Updates
If you need the documentation updated immediately (instead of waiting until Saturday), you can manually trigger the CI workflow in **GitHub Actions**.
