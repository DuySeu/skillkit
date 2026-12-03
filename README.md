<h1 align="center">Skills Kit</h1>

<p align="center">
  <b>40+ agentic skill cài bằng một lệnh, cho Claude Code, Cursor, Codex, Copilot, Kiro, Gemini CLI và 70+ agent khác.</b>
</p>

<p align="center">
  <a href="https://github.com/DuySeu/skillkit/stargazers"><img src="https://img.shields.io/github/stars/DuySeu/skillkit?style=flat" alt="Stars"></a>
  <a href="https://github.com/DuySeu/skillkit/commits/main"><img src="https://img.shields.io/github/last-commit/DuySeu/skillkit" alt="Last commit"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/DuySeu/skillkit" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/skills-40%2B-blue" alt="Skills">
  <img src="https://img.shields.io/badge/node-%E2%89%A5%2022.20-339933?logo=node.js&logoColor=white" alt="Node >= 22.20">
</p>

<p align="center">
  <a href="#cài-đặt">Cài đặt</a> ·
  <a href="#danh-mục-skill">Danh mục skill</a> ·
  <a href="#cách-dùng">Cách dùng</a> ·
  <a href="#phát-triển-skill">Phát triển skill</a> ·
  <a href="#công-cụ-đi-kèm">Công cụ đi kèm</a>
</p>

---

Skills Kit là bộ **skill** (file `SKILL.md` kèm script và tài liệu tham chiếu) giúp trợ lý AI code theo một quy trình có kỷ luật thay vì đoán: lên kế hoạch trước khi code, debug có hệ thống, review trước khi merge, chốt design system trước khi dựng UI.
Mỗi skill tự kích hoạt dựa trên mô tả của nó, nên sau khi cài bạn chỉ cần làm việc như bình thường. Bộ skill cài qua [`skills` CLI](https://github.com/vercel-labs/skills), nên dùng được với mọi agent mà CLI hỗ trợ.

## Tính năng

- 🧠 **Quy trình làm việc**: brainstorm → viết plan → thực thi bằng subagent → verify trước khi báo xong
- 🐞 **Debug & review**: debug có hệ thống, TDD, review code hai chiều (gửi và nhận)
- 🎨 **Frontend**: chốt palette + token trước khi code UI, audit và thiết kế animation, chọn thư viện UI
- 📐 **Tài liệu & sơ đồ**: README, proposal, project plan, sơ đồ kiến trúc xuất HTML
- 🛠️ **Tạo skill / agent**: `skill-creator`, `mcp-builder`, `harness` để tự viết thêm skill
- ⚡ **Một lệnh cài**: symlink vào thư mục agent, cập nhật bằng `npx skills update`

## Cài đặt

**Yêu cầu:** [Node.js](https://nodejs.org) **≥ 22.20**. Node cũ hơn sẽ báo lỗi `does not provide an export named 'glob'`.

```bash
npx skills add https://github.com/DuySeu/skillkit
```

Lệnh trên hỏi bạn chọn skill nào và cài cho agent nào. Các biến thể thường dùng:

```bash
npx skills add https://github.com/DuySeu/skillkit --skill ui-planning   # cài đúng 1 skill
npx skills add https://github.com/DuySeu/skillkit --all                 # mọi skill, mọi agent phát hiện được
npx skills add https://github.com/DuySeu/skillkit -g                    # cài toàn cục (~/.claude/skills, ...)
npx skills add https://github.com/DuySeu/skillkit -l                    # chỉ liệt kê, không cài
```

Mặc định CLI tạo symlink vào thư mục của agent (ví dụ `./.claude/skills`); thêm `--copy` nếu muốn copy file.

<details>
<summary>Nâng cấp Node.js</summary>

Kiểm tra bằng `node -v`, rồi nâng cấp qua [nvm](https://github.com/nvm-sh/nvm) (macOS/Linux) hoặc [nvm-windows](https://github.com/coreybutler/nvm-windows):

```bash
nvm install 22 && nvm use 22
```

</details>

### Cập nhật và gỡ

```bash
npx skills update     # kéo bản mới nhất
npx skills remove     # gỡ skill đã cài
```

## Cách dùng

Không cần gọi skill thủ công: agent đọc phần `description` của từng skill và tự kích hoạt khi yêu cầu khớp. Ví dụ trong Claude Code:

```text
> Thêm tính năng export CSV cho trang báo cáo
  ↳ brainstorming → writing-plans → subagent-driven-development

> Test này fail ngẫu nhiên, tìm nguyên nhân giúp tôi
  ↳ systematic-debugging

> Chọn màu và typography cho app chat trước khi code
  ↳ ui-planning  (sinh docs/DESIGN.md + docs/index.css)
```

Muốn gọi trực tiếp thì gõ tên skill dạng slash command: `/readme-writer`, `/eli5 <chủ đề>`, `/skill-creator`.

## Danh mục skill

Skill được nhóm theo thư mục trong [`skills/`](skills/). Chạy `npx skills add https://github.com/DuySeu/skillkit -l` để xem danh sách đầy đủ kèm mô tả.

| Nhóm | Skill tiêu biểu | Dùng khi |
| ---- | --------------- | -------- |
| [`documents/`](skills/documents/) | `brainstorming`, `writing-plans`, `executing-plans`, `subagent-driven-development`, `systematic-debugging`, `test-driven-development`, `requesting-code-review`, `verification-before-completion`, `readme-writer`, `proposal-generator`, `travel-planner`, `eli5` | Lên kế hoạch, thực thi, debug, review, viết tài liệu |
| [`engineering/`](skills/engineering/) | `archify`, `codebase-onboarding`, `coding-style`, `diagnosing-bugs`, `refactor-structure`, `security-review` | Làm việc trực tiếp với code: đọc hiểu, refactor, bảo mật, vẽ kiến trúc |
| [`frontend/`](skills/frontend/) | `ui-planning`, `frontend-design`, `minimalist-ui`, `redesign-existing-projects`, `pick-ui-library`, `animate`, `review-animations` | Thiết kế UI, design token, animation |
| [`creator/`](skills/creator/) | `skill-creator`, `mcp-builder`, `harness`, `evolve`, `claude-md-improver` | Viết skill, MCP server, đội agent và `CLAUDE.md` |

Ngoài skill, thư mục [`agents/`](agents/) chứa vài subagent cho Claude Code (AI engineer, code reviewer, prompt engineer, …). Copy file `.md` vào `~/.claude/agents/` hoặc `.claude/agents/` của project để dùng.

## Phát triển skill

Clone repo rồi làm việc ngay trong đó. `.claude/skills/` và `.kiro/skills/` ở gốc repo chứa symlink trỏ ngược vào `skills/`, nên sửa `SKILL.md` là có hiệu lực ngay mà không cần cài lại.

```bash
git clone https://github.com/DuySeu/skillkit && cd skillkit

# Tạo symlink cho mọi skill (đổi .claude thành .kiro cho Kiro CLI)
for d in skills/*/*/; do
  ln -sfn "../../$d" ".claude/skills/$(basename "$d")"
done
```

Viết hoặc sửa skill bằng `/skill-creator`. Trước khi coi skill là xong:

```bash
# 1. Validate frontmatter và cấu trúc
cd skills/creator/skill-creator && python3 -m scripts.quick_validate ../../<nhom>/<ten-skill>

# 2. Đảm bảo CLI thấy đủ skill (số lượng phải khớp số thư mục skill)
npx skills add . -l
```

Sau đó đối chiếu checklist trong [`skills/creator/skill-creator/references/best-practices.md`](skills/creator/skill-creator/references/best-practices.md).

> [!IMPORTANT]
> `description` trong frontmatter **không được** chứa dấu hai chấm theo sau là khoảng trắng nếu chưa đặt cả chuỗi trong dấu nháy. CLI parse nó như YAML và **lặng lẽ bỏ qua** skill lỗi.

## Công cụ đi kèm

### `script/global_link.sh`: sửa config toàn cục của agent ngay trong repo

Tạo symlink từ `global/<agent>/` tới config cấp user của từng agent, để mở và sửa chúng trong workspace này.

```bash
bash script/global_link.sh
```

| Agent  | Nguồn       | Entry được link                                                  |
| ------ | ----------- | ---------------------------------------------------------------- |
| claude | `~/.claude` | `CLAUDE.md` `settings.json` `skills` `agents` `commands` `rules` |
| cursor | `~/.cursor` | `skills` `rules` `agents` `mcp.json`                             |
| kiro   | `~/.kiro`   | `skills` `steering` `agents` `settings` `powers`                 |
| codex  | `~/.codex`  | `AGENTS.md` `config.toml` `skills`                               |
| gemini | `~/.gemini` | `GEMINI.md` `settings.json`                                      |

Mỗi dòng kết quả là `link` (đã tạo symlink), `keep` (có file thật trùng tên nên bỏ qua) hoặc `skip` (máy không cài agent đó). Script chỉ link entry **đã tồn tại**, không đụng tới file auth, history hay cache, và chạy lại bao nhiêu lần cũng được. Nội dung `global/` bị gitignore vì chứa đường dẫn riêng của từng máy.

> [!WARNING]
> Sửa file trong `global/` là sửa **config thật** trong home: không hiện diff trong repo, và `rg`/`grep` bỏ qua thư mục này nếu không có `--follow`.

<details>
<summary>Chạy trên Windows và các lưu ý khác</summary>

- **Git Bash:** bật **Developer Mode** (Settings → System → For developers) trước lần chạy đầu, hoặc chạy Git Bash bằng quyền Administrator. Nếu thiếu quyền, script dừng và báo lỗi chứ không lặng lẽ copy file.
- **PowerShell:** gọi đúng bash của Git. Lệnh `bash` trần có thể trỏ sang WSL, khi đó `$HOME` là home của Linux:

  ```powershell
  & "C:\Program Files\Git\bin\bash.exe" script/global_link.sh
  ```

- **Entry chưa tồn tại thì không được link.** Tạo trước rồi chạy lại:

  ```bash
  mkdir -p ~/.claude/skills && touch ~/.claude/CLAUDE.md
  bash script/global_link.sh
  ```

- **Gặp dòng `keep`** sau khi từng chạy `ln -s` trên Windows lúc chưa bật Developer Mode: đó là bản copy. Xóa nó trong `global/<agent>/` rồi chạy lại.
- **Repo nằm trong OneDrive, Dropbox hoặc iCloud:** dịch vụ sync có thể đi theo symlink và đẩy config trong home lên cloud. Nên đặt repo ngoài thư mục sync.

</details>

### `project/`: template convention cho project Python

[`project/demo/`](project/demo/) và [`project/production/`](project/production/) chứa cặp `coding-conventions.md` + `folder-structure.md` (mỗi step một file trong `core/`, helper trong `utils/`, logging tập trung qua [`project/logging.py`](project/logging.py)). Copy vào `.kiro/steering/` hoặc ghép vào `CLAUDE.md` của project đích để trợ lý tự nạp.

## Đóng góp

Issue và pull request đều được chào đón. Với skill mới, hãy chạy bước validate ở [Phát triển skill](#phát-triển-skill) và ghi rõ skill giải quyết vấn đề gì trong mô tả PR.

## Ghi công

Một số skill được điều chỉnh từ bộ skill của cộng đồng (ví dụ `skill-creator`, `mcp-builder` từ Anthropic; nhóm planning/debugging theo phong cách *superpowers*). Bản quyền của các phần đó thuộc tác giả gốc.

## License

[MIT](LICENSE) © DuySeu
