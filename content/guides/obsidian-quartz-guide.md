---
title: "Hướng Dẫn Sử Dụng Obsidian + Quartz"
publish: true
date: "2025-10-13"
tags: ["obsidian", "quartz", "guide", "digital-garden"]
---

# 📚 Hướng Dẫn Sử Dụng Obsidian + Logseq

> **Building a Second Brain with Digital Garden Approach**

---

## 🎯 Tại Sao Dùng Obsidian + Quartz?

### **Obsidian - Private Knowledge Base**
- ✅ Local-first (data của bạn)
- ✅ Lightning fast
- ✅ Graph view visualize connections
- ✅ Plugins ecosystem
- ✅ Customizable
- ✅ Works offline

### **Quartz - Public Digital Garden**
- ✅ Publish selected notes only
- ✅ Beautiful, responsive design
- ✅ Full-text search
- ✅ Backlinks & graph view
- ✅ Static site (fast, secure)
- ✅ GitHub Pages free hosting

### **Combined Workflow**
```
Obsidian (Private) → Quartz (Public) → Website (Share)
     ↓                    ↓                 ↓
  Create & Learn      Select & Polish     Share & Connect
```

---

## 📁 Cấu Trúc Folders Khuyến Nghị

```
Obsidian Vault/
├── 📁 Public/                   # ✅ Publish được
│   ├── 📁 Blog/                 # Articles, posts
│   ├── 📁 Notes/                # Knowledge base
│   ├── 📁 Projects/             # Project docs
│   └── 📁 Resources/            # Resources, links
│
├── 📁 Private/                  # ❌ KHÔNG publish
│   ├── 📁 Work/                 # Work notes
│   ├── 📁 Personal/             # Personal thoughts
│   └── 📁 Drafts/               # Drafts, WIP
│
├── 📁 Templates/                 # ❌ Templates
├── 📁 Daily/                     # ❌ Daily notes
├── 📁 Attachments/               # ✅ Images, files
│   ├── 📁 public/               # ✅ Public images
│   └── 📁 private/              # ❌ Private images
│
└── 📁 Meta/                      # ✅ Meta info
    ├── 📁 Maps/                 # MOCs, index files
    └── 📁 Tags/                 # Tag management
```

---

## 📝 Cách Publish Note Từ Obsidian

### **Step 1: Thêm Frontmatter**

Thêm vào đầu note muốn publish:

```markdown
---
title: Tên Note Hiển Thị
publish: true    # ⭐ BẮT BUỘC
date: 2025-10-13
tags:
  - tag1
  - tag2
  - topic
---

# Nội dung note...
```

**Quan trọng:**
- `publish: true` - Note sẽ được publish
- `publish: false` hoặc không có - Private note
- `title` - Tên hiển thị trên website
- `date` - Ngày publish
- `tags` - Tags để organize

### **Step 2: Viết Content Với Obsidian Features**

**Wikilinks:**
```markdown
Link đến note khác: [[Tên Note]]
Với alias: [[Tên Note|Text hiển thị]]
Đến heading: [[Tên Note#Heading]]
Đến block: [[Tên Note^block-id]]
```

**Tags:**
```markdown
Inline tags: #supply-chain #scm
Frontmatter tags: (đã có ở trên)
```

**Images:**
```markdown
Obsidian style: ![[image.png]]
Markdown: ![Alt text](path/to/image.png)
```

**Callouts:**
```markdown
> [!note] Ghi chú
> Nội dung ghi chú

> [!warning] Cảnh báo
> Nội dung cảnh báo

> [!tip] Mẹo
> Nội dung mẹo

> [!important] Quan trọng
> Nội dung quan trọng
```

**Tables:**
```markdown
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Data 1   | Data 2   | Data 3   |
| Data 4   | Data 5   | Data 6   |
```

### **Step 3: Commit & Push**

```bash
cd "/Users/nguyenhoangson/Documents/Obsidian Vault"
git add .
git commit -m "Add new note about [topic]"
git push
```

### **Step 4: Deploy**

**Automatic:** Website update sau 6 giờ

**Manual:**
1. Vào GitHub Actions
2. Run workflow "Sync and Deploy"
3. Chờ 2-3 phút
4. Website updated!

---

## 🎨 Best Practices

### **1. Folder Organization**
- **Public/:** Notes muốn chia sẻ
- **Private/:** Notes cá nhân, work-sensitive
- **Templates/:** Template patterns
- **Daily/:** Daily notes (journal)

### **2. Naming Conventions**
- **Descriptive names:** `supply-chain-management.md` thay vì `scm.md`
- **Date prefixes:** `2025-10-13-meeting-notes.md`
- **Version numbers:** `project-v2.md` khi có major update

### **3. Linking Strategy**
- **Every note should link to others**
- **Create MOCs (Maps of Content)**
- **Use descriptive link text**
- **Avoid orphan notes**

### **4. Content Strategy**
- **Evergreen content优先** - notes không bị lỗi thời
- **Progressive disclosure** - từ overview đến detail
- **Practical examples** - apply đến real situations
- **Cross-reference** - link related concepts

---

## 🛠️ Advanced Features

### **1. Dataview Queries (Obsidian)**
```markdown
Hiển thị tất cả published notes:
```dataview
TABLE file.mtime as "Last Modified"
FROM ""
WHERE publish = true
SORT file.mtime DESC
```

### **2. Templates**
Tạo templates cho các loại notes:

**Concept Note Template:**
```markdown
---
title: "[Concept Name]"
publish: true
date: <% tp.date.now("YYYY-MM-DD") %>
tags:
  - concept
  - [topic]
---

# [Concept Name]

## 📖 Definition
<!-- Định nghĩa rõ ràng -->

## 🎯 Why Important
<!-- Tại sao quan trọng -->

## 🔗 Key Relationships
<!-- Link đến concepts khác -->

## 💼 Practical Applications
<!-- Ứng dụng thực tế -->

## 📚 Further Reading
<!-- Resources để học thêm -->

---

#concept #<% tp.file.title %>
```

### **3. MOCs (Maps of Content)**
Tạo index notes cho các topics lớn:

```markdown
---
title: "[Topic] MOC"
publish: true
date: 2025-10-13
tags:
  - moc
  - [topic]
---

# [Topic] Map of Content

## 🎯 Overview
<!-- Tổng quan về topic -->

## 📑 Core Concepts
- [[Concept 1]]
- [[Concept 2]]
- [[Concept 3]]

## 🔄 Related Topics
- [[Related Topic 1]]
- [[Related Topic 2]]

## 💼 Applications
- [[Application Example 1]]
- [[Application Example 2]]

## 📚 Learning Path
1. Start with [[Basic Concept]]
2. Then [[Intermediate Concept]]
3. Finally [[Advanced Concept]]

---

#moc #[topic]
```

---

## 📊 Workflow Examples

### **1. Learning New Topic**
```
1. Tạo note với Concept template
2. Đọc resources, thêm content
3. Link đến existing notes
4. Tạo exercises/examples
5. Add publish: true khi ready
6. Create MOC if topic lớn
```

### **2. Project Documentation**
```
1. Tạo project note với Project template
2. Add milestones, deadlines
3. Link to meeting notes, decisions
4. Document lessons learned
5. Keep private (publish: false)
6. Extract learnings → public notes
```

### **3. Research Paper Notes**
```
1. Tạo note cho paper
2. Add summary, key insights
3. Link to concepts
4. Create research MOC
5. Extract public insights
```

---

## 🐛 Troubleshooting

### **Note Không Publish Được**
1. ✅ Check `publish: true` có chính xác không?
2. ✅ Git push thành công chưa?
3. ✅ Workflow chạy thành công không?
4. ✅ Note có trong folder bị ignore không?

### **Images Không Hiển Thị**
1. ✅ Image trong `Attachments/public/`?
2. ✅ Link đúng format chưa?
3. ✅ Tên file không có ký tự đặc biệt?

### **Links Không Working**
1. ✅ Note target đã publish chưa?
2. ✅ Tên note chính xác?
3. ✅ Có case sensitivity không?

---

## 📈 Growth Strategy

### **Phase 1: Foundation (Month 1-3)**
- [ ] Setup Obsidian + Quartz workflow
- [ ] Create 10-20 core notes
- [ ] Establish folder structure
- [ ] Build basic linking habits

### **Phase 2: Expansion (Month 4-6)**
- [ ] Create MOCs for main topics
- [ ] Develop templates
- [ ] Build consistent publishing schedule
- [ ] Start connecting notes deeply

### **Phase 3: Optimization (Month 7-12)**
- [ ] Refine organization
- [ ] Create advanced workflows
- [ ] Build audience/community
- [ ] Monetization (if desired)

---

## 🎯 Success Metrics

### **Quantitative:**
- Number of published notes: Target 50+ year 1
- Website traffic: Target 1000+ visitors/month
- Backlinks created: Every note links to 3+ others
- Publishing frequency: 2-3 notes/week

### **Qualitative:**
- Notes help others learn
- Clear writing style
- Practical, actionable content
- Building knowledge ecosystem

---

## 🔄 Maintenance

### **Weekly Tasks:**
- [ ] Review and edit published notes
- [ ] Update outdated information
- [ ] Check broken links
- [ ] Plan content for next week

### **Monthly Tasks:**
- [ ] Review website analytics
- [ ] Update MOCs
- [ ] Clean up old drafts
- [ ] Backup vault

### **Quarterly Tasks:**
- [ ] Major content review
- [ ] Update templates
- [ ] Reorganize if needed
- [ ] Plan learning goals

---

## 📚 Resources

### **Official Documentation:**
- [Obsidian Help](https://help.obsidian.md)
- [Quartz Documentation](https://quartz.jzhao.xyz)
- [GitHub Pages](https://pages.github.com)

### **Community:**
- [Obsidian Discord](https://discord.gg/obsidianmd)
- [Digital Garden Discord](https://discord.gg/digitalgarden)
- [Reddit r/Obsidian](https://reddit.com/r/Obsidian)

### **Learning:**
- [Building a Second Brain](https://buildingasecondbrain.com)
- [Digital Garden Resources](https://maggieappleton.com/garden)
- [Zettelkasten Method](https://zettelkasten.de)

---

#obsidian #quartz #digital-garden #knowledge-management #productivity

*Created: 2025-10-13*
*Last updated: 2025-10-13*