# PHP Lint Action

GitHub Action to lint PHP files for syntax errors using parallel-lint.

## Usage

```yaml
- uses: zeroseven/action-php-lint@v1
  with:
    paths: 'src/'
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `php-version` | PHP version | No | `8.3` |
| `paths` | Paths to lint | No | `.` |
| `exclude` | Paths to exclude | No | `vendor` |
| `extensions` | File extensions | No | `php` |

## License

MIT
