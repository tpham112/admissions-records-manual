# Miscellaneous (AR Tech)

## Communications Management

| Step | Screen |
|------|--------|
| Build email | DOC |
| Build Communication Code | CMC |
| Build Rule targeting a specific screen | RLDE |
| Build screen tracker | ATRK |
| Run process that triggers rule | *(run the process)* |
| Process batch | PCB (Count → Test → Process → History → Delete) |
| Delete Communication Codes | BDCC |
| SLED list | SLED |
| Execute email | PCEX |

!!! note "Screenshot Placeholder"
    PCEX screenshot is in the original Word manual.

---

## Adding Inactive Programs for Students

*Only for students with catalog rights to older years (i.e., continuing students since a specific year).*

**SHAP:**
1. Add application for the older semester and older catalog.
2. Add comments in ASUM regarding why the application was added to push the program.

---

## Add Team Members to Reg Group for RGN Permissions

**RGUS:**
1. Select Reg group `1reg_lead`.
2. Add employee ID to the list.
3. Save All and have them test.

---

## Athletic Interest Survey

Email: staffsupportccctc@openccc.zendesk.com

---

## Backdating Drops for Student Business Office

**STAC:**
1. Take screenshot of the course and save for reference.
2. Backdate the drop to the first day of class and remove the grade if necessary.
3. Save All.
4. Let SBO know to rebill.
5. Once rebill is complete, fix the drop date back to the original date and re-enter the grade if necessary.

---

## Batch Enrollment

**SECT:** Check build date — do not batch on the same day as it is built.

**SLED:**
1. Enter a Saved List name → OK.
2. Click Add (for new list).
3. Detail into the first line.
4. Paste in ID numbers → Save.
5. Verify amount of IDs is correct.
6. Click **Save All**.

**SCBL:** Use previously created list. Enter class name and section number. *(Multiple sections can be enrolled simultaneously if same roster AND same section dates.)*

**BRGN:**

| Field | Value |
|-------|-------|
| Section Blocks | Name used in SCBL |
| RG User Group | `ARSTAFF` |
| Update | **No** first to test |
| Saved List Name | Name used in SLED |

Critical errors requiring removal from SLED: Require Overload Petition / Repeat / Does not meet prereq / Time conflict.

Run again with **Update: Yes** to enroll.

---

## Batch Errors

Production Sites:
1. CCCApply RSCCD Administration
2. Applications
3. CCCApply Administrator
4. Majors

---

## Before Students Can Register

1. **RGWP** — Add the new term.
2. **STWP**
3. **RG9010** — Run for new terms.

---

## Clearing Voicemail Inbox

1. Press **Messages** (cassette icon) on the phone.
2. Press `*`.
3. Enter `48555` and press `#`.
4. Enter passcode and press `#`.
5. Press `1` to listen to messages.
6. Press `7` to delete messages.

---

## Cross-Listed Courses Where Students Are Going Over The Cap

- Check **SXRF**
- Check **Global Capacity**
    - If Global Capacity is set too high then the Division Office needs to fix the section to prevent too many students from registering for classes

---

## Finding Faculty Workloads

1. Pull Up Report
    - Navigate to **Colleague → FWLR**.

    | Field | What To Enter |
    |-------|---------------|
    | Start/End Date | Enter the dates of the terms you are looking for |
    | Faculty Members | Enter the faculty ID number |

    - Click **Save All**.

---

## Finding Closed Reports

1. Pull Up Report
    - Navigate to **Colleague → UTFB**.

    | Field | What To Enter |
    |-------|---------------|
    | Directory File Name | `_HOLD_` |
    | Item Names | `BRGN...` |
    | Browse Options | `Browse` |

    - Click **Save All**.

---

## Last Day to Drop w/ W Calculations

- Fall
    - End of 12th week
    - Sunday
- Spring
    - End of 13th week (because of Spring Break)
    - Sunday

---

## Long Term Sections

For long-term course sections that span across two fiscal years (crossing the July 1st boundary), use the term associated with the class end date.
- **Condition:** Class starts before July 1 and ends after July 1.
- **Action:** Code the section using the term of the final day of class.

---

## MIS Errors

Check path: `\rsccd.org\diststf\Department Directories\App Data RepositoryÐ Audit Reports - Students`

Check the latest reports and fix any outstanding errors. See also [End of Term — Fixing MIS Errors](end-of-term.md#fixing-mis-errors).

---

## Prerequisite Waiver Troubleshooting

### Previous Incorrect Waivers Not Revoked

1. Navigate to **Colleague → XSRWS**.
2. Search for the student and term in question.
3. Check for any prerequisite waivers that were incorrectly applied.
4. If found, let the counselor know to revoke the incorrect waivers.
5. Save the changes and test again.
