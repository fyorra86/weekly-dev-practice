name: daily-log
on:
  schedule:
    - cron: '22 2 * * *'   # 09:22 giờ VN mỗi ngày
  workflow_dispatch:        # cho phép bấm chạy tay để thử
permissions:
  contents: write
jobs:
  log:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: |
          echo "- $(TZ=Asia/Ho_Chi_Minh date '+%Y-%m-%d %H:%M')" >> log.md
          git config user.name "fyorra86"
          git config user.email "281202990+fyorra86@users.noreply.github.com"
          git add log.md
          git commit -m "Daily log $(TZ=Asia/Ho_Chi_Minh date +%F)"
          git push
