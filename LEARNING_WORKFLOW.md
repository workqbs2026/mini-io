# MinIO Documentation - Complete Learning Workflow Guide

## 🎯 Your Journey: Start → Mastery

This guide shows you **exactly** how to use all 7 .md files in the right sequence, with checkpoints to verify understanding.

---

## 📍 The 7 Files & Their Sequence

```
START HERE
    ↓
1. MASTER_INDEX.md (navigation hub)
    ↓
2. QUICK_REFERENCE.md (mental model setup)
    ↓
3. PROJECT_STRUCTURE_ANALYSIS.md (deep structure)
    ↓
4. DEEP_DIVE_ARCHITECTURE.md (how it works)
    ↓
5. GO_PATTERNS_AND_CONCURRENCY.md (coding patterns)
    ↓
6. CROSS_FILE_REFERENCES_AND_IMPORTS.md (connections)
    ↓
7. REVERSE_ENGINEERING_INDEX.md (advanced reference)
    ↓
MASTERY + INDEPENDENCE
```

---

## 📚 Phase 1: Foundation Setup (45 minutes)

### File 1: MASTER_INDEX.md
**Duration:** 15 minutes  
**Goal:** Understand what you have and why

**What to do:**
1. Open MASTER_INDEX.md
2. Read sections:
   - "📚 All Documentation Files" (2 min)
   - "🎯 What Each Document Covers" (5 min - skim)
   - "📊 Statistics Summary" (2 min)
   - Skip detailed reading paths for now

**What you should know after:**
- ✓ You have 7 interconnected documents
- ✓ Each serves a specific purpose
- ✓ Total 4,750+ lines of detailed knowledge
- ✓ Coverage includes structure, architecture, patterns, connections

**Checkpoint:** Can you name the 7 files? (If yes, continue)

**Don't do yet:**
- ❌ Read the detailed "Reading Recommendations" section
- ❌ Go to specific files yet
- ❌ Try to understand everything

---

### File 2: QUICK_REFERENCE.md - PART 1
**Duration:** 30 minutes  
**Goal:** Build your mental file-tree map

**What to do:**

**Section 1: Quick File Tree Structure (10 min)**
```
1. Open QUICK_REFERENCE.md
2. Find section: "## 1️⃣ Quick File Tree Structure"
3. Study this tree carefully:
   - Root level (70 files)
   - /cmd (450+ handler files) - understand categories
   - /internal (34 packages)
   - /buildscripts, /helm, /docs, etc.
4. Focus on understanding:
   - What's at root level?
   - Why is /cmd so big?
   - What's /internal for?
```

**Section 2: Key Statistics (5 min)**
```
1. Find section: "## 2️⃣ Key Statistics"
2. Read and absorb:
   - 876 Go files total
   - 305,000+ lines of code
   - Why these numbers matter
3. Answer: "If I had to split codebase into 3 parts, what would they be?"
   (Answer: HTTP handlers, internal libraries, support files)
```

**Section 3: Feature-Based Code Location Index (15 min)**
```
This is GOLD. Do this carefully:

1. Find section: "## 3️⃣ How to Navigate by Feature"
2. Read the first 3 scenarios completely:
   - "I want to understand how object upload works"
   - "I want to find bucket creation logic"
   - "I want to see metrics collection"
3. For each scenario:
   - Read the file locations listed
   - Understand why those files are involved
   - Note the pattern (entry point → processing → storage/response)
```

**What you should know after:**
- ✓ MinIO folder structure is clear in your mind
- ✓ You understand the 3-layer architecture (HTTP → cmd → internal)
- ✓ You know how to find code for a given feature
- ✓ You recognize that files work together to implement features

**Checkpoint - Complete these:**
```
1. "Where would I look to see how MinIO handles object uploads?"
   Answer: cmd/object-handlers.go, internal/bucket/object/, cmd/handler-api.go

2. "How many main internal packages does MinIO have?"
   Answer: 34

3. "What's the biggest folder by file count?"
   Answer: /cmd with 450+ files

If you got these right, continue!
```

**Don't read yet:**
- ❌ Sections 4-6 in QUICK_REFERENCE.md (coming later)
- ❌ Other markdown files yet
- ❌ Any actual code

---

## 📊 Phase 2: Architecture Understanding (1 hour)

### File 3: PROJECT_STRUCTURE_ANALYSIS.md
**Duration:** 45 minutes  
**Goal:** Detailed understanding of what's where

**What to do:**

**Section 1: Project Overview (5 min)**
```
1. Find: "## 1️⃣ Project Overview"
2. Read quickly:
   - What is MinIO?
   - Key statistics
   - Primary purpose
3. Main insight: MinIO = distributed object storage server
```

**Section 2: Root-Level File Structure (10 min)**
```
1. Find: "## 2️⃣ Root-Level File Structure"
2. Understand these categories:
   - Configuration files (_config.yml, CNAME, go.mod, Makefile)
   - Dockerfile variants (why multiple?)
   - Scripts (buildscripts/, dockerscripts/)
   - Documentation
3. Question to answer: "Why are there multiple Dockerfiles?"
   (Answer: Different build scenarios - CI/CD, release, scratch, hotfix)
```

**Section 3: Source Code Organization (8 min)**
```
1. Find: "## 3️⃣ Source Code Organization"
2. Read the 3-layer architecture:
   - Layer 1: HTTP handlers (cmd/api-*.go, cmd/*-handlers.go)
   - Layer 2: Business logic (cmd/erasure-*.go, cmd/bucket-*.go)
   - Layer 3: Utilities (internal/*)
3. Understand why this layering matters
```

**Section 4: Internal Packages Deep Dive (15 min) - SELECTIVE READ**
```
This section lists 34 packages. Don't memorize all!
Instead:

1. Find: "## 4️⃣ Internal Packages (34 modules)"
2. Skim the package names
3. Read ONLY these categories carefully:
   - auth (authentication/authorization)
   - bucket (bucket operations)
   - dsync (distributed locking) - IMPORTANT
   - event (notifications)
   - grid (cluster communication) - IMPORTANT
   - logger (logging)
   - rest (REST client)
   - storage (disk storage)
4. For other packages, just read the name and 1-line description
```

**Section 5: Command Package (5 min)**
```
1. Find: "## 5️⃣ Command Package (cmd/)"
2. Understanding the organization:
   - api-*.go files (HTTP API implementation)
   - *-handlers.go (specific feature handlers)
   - erasure-*.go (storage engine)
   - bucket-*.go (bucket operations)
   - *_test.go (tests)
3. Key insight: 450+ files, but organized by category
```

**What you should know after:**
- ✓ The 34 internal packages and their main purposes
- ✓ How cmd/ is organized by categories
- ✓ Why different files exist
- ✓ How layers (HTTP → logic → utilities) work

**Checkpoint - Can you answer:**
```
1. "What does the dsync package do?"
   Answer: Distributed locking across cluster

2. "Name 5 internal packages and their purpose"
   Answer: auth (IAM), bucket (ops), dsync (locks), 
           event (notifications), grid (cluster communication)

3. "What's the difference between cmd/bucket-*.go and internal/bucket/?"
   Answer: cmd/ handles HTTP endpoints, internal/bucket/ does the actual work

If 2/3 correct, continue!
```

**Don't read yet:**
- ❌ Sections 6-9 (coming in next phases)
- ❌ Other .md files
- ❌ Actual code files

---

## 🏗️ Phase 3: How Things Work (1.5 hours)

### File 4: DEEP_DIVE_ARCHITECTURE.md
**Duration:** 1.5 hours  
**Goal:** Understand request flows and system design

**What to do:**

**Section 1: System Architecture (20 min)**
```
1. Find: "## 1️⃣ System Architecture"
2. Read:
   - Multi-tier architecture diagram
   - Request processing at each tier
   - Component interactions
3. Focus on understanding:
   - How HTTP requests enter the system
   - How they flow through layers
   - Where decisions are made
   - Where data is stored
```

**Section 2: Request Processing Lifecycle (40 min) - SELECT ONE**
```
This section has 3 scenarios: PUT, GET, Bucket creation.
Do NOT read all three!

Choose THE ONE that's most relevant to you:
- Want to understand object uploads? → Read "PUT Request" (Object Upload)
- Want to understand downloads? → Read "GET Request" (Object Download)
- Want to understand bucket management? → Read "Bucket Creation"

Then read it carefully (20 min):
1. Understand each step
2. Follow the request through layers
3. Note where synchronization happens
4. Identify what files are involved
```

**Section 3: Storage Architecture (20 min)**
```
1. Find: "## 3️⃣ Storage Architecture"
2. Understand:
   - Erasure coding basics (why MinIO uses it)
   - Disk pool organization
   - How data is distributed
   - Recovery from failures
3. Key insight: Redundancy without extra copies
```

**Section 4: Distributed System Design (10 min)**
```
1. Find: "## 4️⃣ Distributed System Design"
2. Understand:
   - Cluster coordination
   - How nodes communicate
   - Consistency model
   - Failure handling
3. Key concept: Quorum-based decisions
```

**What you should know after:**
- ✓ A complete request can flow through the system (from HTTP to disk)
- ✓ Why MinIO is organized in layers
- ✓ How failures are handled
- ✓ Why distributed locking matters
- ✓ How data consistency is maintained

**Checkpoint - Trace the journey:**
```
Mentally trace: "User uploads a file" from start to finish
Can you answer:
1. "Which file handles the HTTP request?" (api-router.go)
2. "Which file stores the data?" (xl-storage.go or similar)
3. "How is redundancy ensured?" (Erasure coding across disks)
4. "What prevents two nodes from overwriting same object?" (Distributed lock)

If you can answer 3/4, continue!
```

**Skip for now:**
- ⏭️ Section 5 "Data Consistency Model" (too deep)
- ⏭️ Section 6-9 (advanced topics)

---

## 🔴 CHECKPOINT: Can You Do This?

Before moving to Phase 4, answer these questions:

```
Question 1: "I want to understand how replication works. 
            Which files would I start looking at?"
            
Question 2: "A request comes in to PUT an object. 
            Name 3 files it would touch."
            
Question 3: "Two MinIO nodes need to coordinate updating 
            an object. What mechanism prevents conflicts?"
            
Question 4: "How many layers does a request pass through?"

Scoring:
4/4 → You're ready for Phase 4
3/4 → Review one section then continue
< 3/4 → Re-read DEEP_DIVE_ARCHITECTURE.md Section 1-2
```

Answers should be:
```
Q1: cmd/bucket-replication-*.go, internal/bucket/replication/
Q2: api-router.go, object-handlers.go, xl-storage.go
Q3: dsync.DRWMutex (distributed lock)
Q4: 3 layers (HTTP → cmd business logic → internal/storage)
```

---

## 💻 Phase 4: Coding Patterns (1 hour)

### File 5: GO_PATTERNS_AND_CONCURRENCY.md
**Duration:** 1 hour  
**Goal:** Understand how MinIO handles concurrency safely

**What to do:**

**Section 1: Concurrency Primitives Overview (10 min)**
```
1. Find: "## Concurrency Primitives Overview"
2. Read the table showing:
   - Primitive: Goroutines, Channels, Mutexes, etc.
   - Where used: Which files
   - Why needed: What problem it solves
3. This table is GOLD - you'll reference it constantly
```

**Section 2-7: Pick Your Focus Areas (30 min)**
```
Choose based on what you'll work on:

If: "I'll work on server startup, background tasks"
→ Read: Section 2 "Goroutines Usage Patterns"
   Focus: "Server Initialization" subsection

If: "I'll work on event distribution, notifications"
→ Read: Section 3 "Channels in MinIO"
   Focus: "Signal Channels" and "Pub-Sub Pattern"

If: "I'll work on shared state, thread safety"
→ Read: Section 4-5 "Mutex & Synchronization"

If: "I'll work on cluster operations"
→ Read: Section 6 "Distributed Locking"
```

**Section 8: Concurrency Safety Checklist (20 min)**
```
This is CRUCIAL for writing safe code.

1. Find: "## Concurrency Safety Checklist"
2. Read every point
3. When writing code later, use this as a checklist:
   - [ ] Shared state protected?
   - [ ] Goroutine cleanup (WaitGroup)?
   - [ ] Channels closed properly?
   - [ ] Deadlock possible?
   - [ ] Race conditions possible?
4. Bookmark this section!
```

**What you should know after:**
- ✓ What concurrency primitives are used (goroutines, channels, mutexes)
- ✓ Where in the codebase they appear
- ✓ How to recognize unsafe patterns
- ✓ Checklist for writing safe concurrent code

**Checkpoint - Identify patterns:**
```
You're reading code and see:
    var mu sync.RWMutex
    mu.RLock()
    config := globalConfig
    mu.RUnlock()

What pattern is this? 
Answer: RWMutex to protect shared read-heavy state

Can you identify this correctly? If yes, continue!
```

**Don't read yet:**
- ❌ Sections 9-13 (too specific, use as reference)
- ❌ Error handling patterns (for later)

---

## 🔗 Phase 5: How Files Connect (45 minutes)

### File 6: CROSS_FILE_REFERENCES_AND_IMPORTS.md
**Duration:** 45 minutes  
**Goal:** Understand how different files work together

**What to do:**

**Section 1: Import Dependency Map (10 min)**
```
1. Find: "## 1️⃣ Import Dependency Map"
2. Understand three layers:
   - Layer 1 (HTTP): Handlers that accept web requests
   - Layer 2 (cmd): Business logic and operations
   - Layer 3 (internal): Utilities and libraries
3. Key insight: Each layer only depends on layers below
```

**Section 2: Major File Groups (15 min)**
```
1. Find: "## 2️⃣ Major File Groups & Their Interactions"
2. Read about 4 main groups:
   - HTTP Handlers Group
   - Storage Engine Group
   - Replication Group
   - Locking Group
3. For each group:
   - Understand what files are involved
   - How they interact
   - What problem they solve
```

**Section 3: Critical Cross-File References (10 min)**
```
1. Find: "## 3️⃣ Critical Cross-File References"
2. Learn how to trace:
   - Function calls across files
   - Interface implementations
   - Shared state access
3. Example: "globalObjectAPI is initialized in server-main.go, 
            used by all handlers"
```

**Section 4: How to Navigate (10 min)**
```
1. Find: "## 4️⃣ How to Navigate Between Files"
2. Learn 4 navigation patterns:
   - Following operation execution
   - Finding type implementations
   - Tracing global state
   - Implementation mapping
3. When stuck, use these patterns!
```

**What you should know after:**
- ✓ How HTTP requests flow through file layers
- ✓ Which files depend on which
- ✓ How to trace execution across files
- ✓ Where to look for related functionality

**Checkpoint - Trace a path:**
```
Question: "User uploads object to /my-bucket/file.txt.
          Starting from api-router.go, which files does 
          the request touch in sequence?"

Your answer should be:
1. api-router.go (entry)
2. object-handlers.go (business logic)
3. internal/bucket/object/ (storage operations)
4. internal/xl-storage.go (disk write)

Can you trace this? If yes, continue!
```

**Skim, don't memorize:**
- ⏭️ Section 5-7 (reference material)

---

## 🛠️ Phase 6: Using Files in Practice (30 minutes)

### File 2 (Revisited): QUICK_REFERENCE.md - PARTS 2-3
**Duration:** 30 minutes  
**Goal:** Learn how to apply docs while actually coding

**Now read:**

**Section 4: Common Code Patterns**
```
1. Find: "## 4️⃣ Common Code Patterns"
2. When you need to implement something:
   - Add a feature → Find similar pattern here
   - Debug an issue → Find matching pattern here
   - Write concurrent code → Find goroutine pattern here
```

**Section 5: Testing Locations**
```
1. Find: "## 5️⃣ Testing & Development Quick Start"
2. Bookmark this:
   - Where tests are located
   - How to run tests
   - What test patterns are used
```

**Section 6: Important Concepts**
```
1. Find: "## 6️⃣ Important Concepts Explained"
2. Understand:
   - Erasure coding
   - Quorum
   - Distributed locking
   - Event notification
3. These will come up in code
```

**What you should know now:**
- ✓ How to find code patterns you need
- ✓ Where tests are and how to add them
- ✓ Key concepts that appear in code

---

## 📖 Phase 7: Advanced Reference (As Needed)

### File 7: REVERSE_ENGINEERING_INDEX.md
**Duration:** 30 minutes (only when needed)  
**Goal:** Understand advanced queries and deep dives

**When to use this file:**
- You've read the other 6 files
- You want to understand something specific deeply
- You need detailed package descriptions
- You want to understand how server startup works in detail

**This file contains:**
- Deep dives into each package (4 packages in detail)
- Server startup sequence (exact order of operations)
- Advanced query examples
- Cross-referencing between concepts

**Use as: Reference material, not required reading**

---

## 🎓 The Complete Learning Timeline

### Day 1 (2.5 hours)
```
Time    Activity                          Files
----    --------                          -----
0:00    Read MASTER_INDEX.md intro        File 1 (15 min)
0:15    QUICK_REFERENCE.md Part 1         File 2 Part 1 (30 min)
0:45    CHECKPOINT 1 - Can you name files?
0:50    PROJECT_STRUCTURE_ANALYSIS        File 3 (45 min)
1:35    CHECKPOINT 2 - Can you locate packages?
1:40    Reflect on what you've learned    (20 min)
2:00    Done for today - let it sink in

OUTCOME: Understand what MinIO does and where things are
```

### Day 2 (1.5 hours)
```
Time    Activity                          Files
----    --------                          -----
0:00    Review Day 1 learnings            (15 min)
0:15    DEEP_DIVE_ARCHITECTURE.md         File 4 (1 hour)
        (Pick ONE scenario: PUT/GET/Create)
1:15    CHECKPOINT 3 - Trace a request
1:25    Reflect on how it works           (10 min)
1:35    Done for today

OUTCOME: Understand request flow and system design
```

### Day 3 (1.5 hours)
```
Time    Activity                          Files
----    --------                          -----
0:00    Review Day 2 - Trace again        (10 min)
0:10    GO_PATTERNS_AND_CONCURRENCY       File 5 (50 min)
0:60    CROSS_FILE_REFERENCES            File 6 (30 min)
1:30    CHECKPOINT FINAL - Code patterns? (20 min)

OUTCOME: Understand concurrency and file interactions
```

### Day 4 (1 hour)
```
Time    Activity                          Files
----    --------                          -----
0:00    QUICK_REFERENCE Part 2            File 2 Part 2 (30 min)
0:30    Review and integrate all learning (30 min)
1:00    READY TO CODE!

OUTCOME: Know where to find everything
```

### Optional Deep Dives (As Needed)
```
If you need specific knowledge:
- REVERSE_ENGINEERING_INDEX.md (advanced queries)
- Specific sections from other files
- Use MASTER_INDEX.md to navigate

This is unlimited - reference as you work
```

---

## 🔍 How to Read Each File Type

### Documentation Reading Tips

**For MASTER_INDEX & QUICK_REFERENCE:**
```
✓ Skim tables
✓ Use Ctrl+F to search
✓ Focus on section headers
✓ Don't memorize, bookmark
```

**For PROJECT_STRUCTURE_ANALYSIS:**
```
✓ Read sequentially
✓ Take mental notes of numbers (34 packages, 450+ files)
✓ Understand categorization
✓ Create mental map
```

**For DEEP_DIVE_ARCHITECTURE:**
```
✓ Read carefully once
✓ Pick ONE scenario to trace
✓ Visualize the flow
✓ Reference later as needed
```

**For GO_PATTERNS_AND_CONCURRENCY:**
```
✓ Read overview table
✓ Deep dive into relevant patterns
✓ Bookmark checklist section
✓ Reference when writing code
```

**For CROSS_FILE_REFERENCES:**
```
✓ Read sections 1-4 carefully
✓ Use navigation patterns section
✓ Reference when tracing code
✓ Come back when lost
```

**For REVERSE_ENGINEERING_INDEX:**
```
✓ Read only when you need specifics
✓ Use as detailed reference
✓ Deep package information
✓ Advanced topics
```

---

## 🎯 Practical Exercise: Your First Task

After completing Day 1-3, try this to verify understanding:

### Exercise: "Trace Object Upload"

**Goal:** Follow a PUT request from HTTP entry to disk write

**Steps:**
1. Open QUICK_REFERENCE.md and find: "I want to understand how object upload works"
2. Note the files listed
3. Open DEEP_DIVE_ARCHITECTURE.md → Find "PUT Request" section
4. Read and trace the flow
5. For each step, find the actual file (using CROSS_FILE_REFERENCES_AND_IMPORTS.md)
6. Verify using GO_PATTERNS_AND_CONCURRENCY.md: Where are goroutines/channels used?

**Expected outcome:**
- You can name 5+ files involved in object upload
- You understand each file's role
- You know where concurrency is used
- You could find the code yourself

---

## ✅ Mastery Checklist

After all phases, you should be able to:

### Knowledge
- ✓ Name 34 internal packages and their purpose
- ✓ Explain the 3-layer architecture
- ✓ Trace any request from HTTP entry to disk
- ✓ Identify concurrency patterns in code
- ✓ Find any file in < 1 minute

### Skills
- ✓ Add a new handler file
- ✓ Implement a background task (with goroutines)
- ✓ Find where a bug might be
- ✓ Add tests for your code
- ✓ Write thread-safe code

### Confidence
- ✓ You can read MinIO code without feeling lost
- ✓ You know where to look for patterns
- ✓ You understand tradeoffs MinIO makes
- ✓ You can implement features following existing patterns
- ✓ You can debug issues systematically

---

## 🚀 After Mastery: Your Workflow

Once you've completed all phases, here's how you'll work:

```
Task arrives
    ↓
"Which file should I look at?"
    ↓
QUICK_REFERENCE.md - Feature search (< 1 min)
    ↓
"How does this flow work?"
    ↓
DEEP_DIVE_ARCHITECTURE.md - Find scenario (< 5 min)
    ↓
"Which files interact here?"
    ↓
CROSS_FILE_REFERENCES - Trace connections (< 5 min)  
    ↓
"Any concurrency concerns?"
    ↓
GO_PATTERNS_AND_CONCURRENCY - Review patterns (< 5 min)
    ↓
Open specific files and implement
    ↓
Reference docs only if uncertain
```

**Total decision time: < 20 minutes. Code time: Depends on task.**

---

## 📞 When You Get Stuck

**Problem:** "I don't know which file to look at"
→ **Solution:** Open QUICK_REFERENCE.md, search your problem

**Problem:** "I understand the file but not how it connects"
→ **Solution:** Open CROSS_FILE_REFERENCES_AND_IMPORTS.md

**Problem:** "How does this flow work?"
→ **Solution:** Open DEEP_DIVE_ARCHITECTURE.md

**Problem:** "Is this concurrency pattern safe?"
→ **Solution:** Open GO_PATTERNS_AND_CONCURRENCY.md checklist

**Problem:** "Why does this file exist?"
→ **Solution:** Open PROJECT_STRUCTURE_ANALYSIS.md

**Problem:** "What's the server doing at startup?"
→ **Solution:** Open REVERSE_ENGINEERING_INDEX.md "Server Startup" section

---

## 🎓 Final Advice

### Key Principles:

1. **Don't try to read everything at once**
   - Follow the phases in order
   - Each builds on previous knowledge
   - By design, you'll understand more each phase

2. **Use docs while coding, not before**
   - Read phases 1-3 to understand basics
   - Use docs as reference while actual coding
   - Real problems sharpen your understanding

3. **Bookmark these sections:**
   - QUICK_REFERENCE.md - file locations
   - GO_PATTERNS_AND_CONCURRENCY.md - concurrency checklist
   - MASTER_INDEX.md - when lost

4. **Reference these only when needed:**
   - REVERSE_ENGINEERING_INDEX.md - advanced topics
   - Detailed sections of PROJECT_STRUCTURE_ANALYSIS.md
   - Advanced sections of DEEP_DIVE_ARCHITECTURE.md

5. **The 80/20 Rule:**
   - 20% of docs (60 pages) give you 80% of understanding
   - That's mostly Phases 1-4 (QUICK_REFERENCE, PROJECT_STRUCTURE, DEEP_DIVE, PATTERNS)
   - The rest is depth for when you need it

---

## 🏁 Your Success Metrics

| Metric | By Day 1 | By Day 2 | By Day 3 | After 1 Week |
|--------|----------|----------|----------|--------------|
| Know project structure | ✓ | ✓ | ✓ | ✓ |
| Trace a request | ✗ | ✓ | ✓ | ✓ |
| Find any file | ~ | ~ | ✓ | ✓ |
| Identify patterns | ✗ | ✗ | ✓ | ✓ |
| Write safe code | ✗ | ✗ | ✓ | ✓ |
| Independent | ~ | ~ | ~ | ✓ |

---

## 🎬 Start Now!

**Your first step (Do this now):**

1. Open this file: MASTER_INDEX.md
2. Spend 15 minutes reading it
3. Then open: QUICK_REFERENCE.md
4. Spend 30 minutes on file tree section
5. Stop and reflect

**Tomorrow, continue with Day 2.**

---

## 📋 Quick Navigation

While learning, keep this bookmark reference:

| Need | File | Section | Time |
|------|------|---------|------|
| Overview | MASTER_INDEX | Overview | 5 min |
| File locations | QUICK_REFERENCE | Scenarios | 5 min |
| Package purpose | PROJECT_STRUCTURE | Packages | 10 min |
| Request flow | DEEP_DIVE | Lifecycle | 15 min |
| Concurrency | GO_PATTERNS | Overview table | 5 min |
| File relations | CROSS_FILE | Reference | 10 min |
| Deep info | REVERSE_ENGINEERING | Packages | 20 min |

---

**Remember:** This journey transforms you from "lost in code" to "I can navigate MinIO confidently."

**Timeline: 4 days to competency. 2 weeks to mastery.**

**Start with MASTER_INDEX.md. Right now.**

