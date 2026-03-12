# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal PHP repository ("Sotbit Learn") containing a single static HTML page served via PHP (`task/index.php`). There is no build step, no package manager, no database, and no test framework.

### Running the dev server

```
php -S 0.0.0.0:8000 -t /workspace/task
```

The page is then accessible at `http://localhost:8000/index.php`.

### Notes

- The `.php` file contains only static HTML (no PHP logic), but must be served through PHP's built-in server to exercise the runtime correctly.
- There are no lint, test, or build commands in this repository.
- No dependencies or package managers are used.
