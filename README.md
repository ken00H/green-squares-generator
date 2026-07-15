# GitHub Green Squares Generator 🟩

A simple, lightweight Bash script designed to populate your GitHub contribution graph (green squares) for any specified year with a randomized, natural-looking distribution of commits.

## Features

- **Custom Year Target**: Easily generate commits for any year (defaults to `2025`).
- **Natural Activity Pattern**: Randomly creates between `1` and `3` commits per day so your contribution activity looks organic.
- **Randomized Timing**: Each commit is generated at a randomized hour and minute.
- **Secure Token Authentication**: Authenticates with a GitHub Personal Access Token (PAT) without storing or hardcoding it in the script.
- **Auto-attribution**: Uses the `<username>@users.noreply.github.com` email address format so commits are correctly attributed to your GitHub profile.

## Prerequisites

1. **GitHub Personal Access Token (PAT)**:
   - Go to your GitHub Settings -> Developer Settings -> Personal Access Tokens (Classic or Fine-grained).
   - Ensure the token has the `repo` scope (or Read & Write permissions to `Contents` for the target repository).
2. **Empty Repository**:
   - Create a new, completely empty repository named exactly after your target year (e.g., `2025`) on GitHub. **Do not** initialize it with a README, `.gitignore`, or license.

## Usage

1. Save the `green-squares.sh` script to your local machine.
2. Run the script:
   ```bash
   bash green-squares.sh
   ```
3. When prompted, enter your GitHub Username and your Personal Access Token.
4. Check your GitHub profile to see your updated contribution graph!

## Customization

To change the target year:
- Open `green-squares.sh` in a text editor.
- Change `YEAR="2025"` (on line 4) to your desired year (e.g., `2024` or `1970`). Note that you must create a matching empty repository on GitHub for that year.
