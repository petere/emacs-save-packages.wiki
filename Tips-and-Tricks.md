# Tips and Tricks

## Automatically save packages after installing, updating, or deleting packages

by [@verdammelt](https://github.com/verdammelt)

```elisp
(defadvice package-menu-execute (after save-package-list)
  "Save the new package list after a change"
  (message "Saving package list.")
  (save-packages))
(ad-activate 'package-menu-execute)
```