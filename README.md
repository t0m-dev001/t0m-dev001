# Hi, I'm EJ

Senior SAP ABAP and CRM technical consultant in Jakarta, with 13+ years in ABAP. I build custom SAP applications, repair the ones that already exist, and read short dumps so other people don't have to.

```abap
DATA(ls_me) = VALUE ty_consultant(
  role     = 'SAP ABAP & CRM Technical Consultant'
  base     = 'Jakarta, UTC+7'
  classic  = 'Dialog programming, BAdIs, ALV, RICEFW'
  modern   = 'CDS, RAP, OData, Fiori Elements'
  crm      = 'WebUI, BSP, BOL'
  off_duty = 'Street photography' ).

IF sy-datum = lv_friday.
  RAISE EXCEPTION TYPE zcx_no_transport_today.
ENDIF.
```

## Things I've built

**[ST22 autopsy room](https://claude.ai/artifact/MpN9KYsUQDZ2UrUJx3fVqL)**
Paste an ABAP short dump and get the cause of death, the clues found in the dump and what to check next. It covers 57 runtime errors, 18 of them with the guilty code and the fix.

**[Cutover weekend](https://claude.ai/artifact/AJXXMGx8GPYhQXNAyFYwtr)**
A planner for go-live weekends and whole projects. It shows the critical path, who should do what now, who is booked twice, and how many coffees the night shift needs.

**[Daily tracker](https://claude.ai/artifact/MTURz7ypbhDwqjhGCcjKEm)**
For days with five things open at once: ranked tasks, deadlines, a note on where you stopped, and a daily report to copy.

**[BAPI, an ABAP companion](https://github.com/t0m-dev001/abap_companion)**
A small Electron app for Windows that floats on the desktop: AI chat for ABAP questions using your own Google or Anthropic API key, plus workday reminders.

## Open source

**[geekmagic-hacs](https://github.com/adrienbrault/geekmagic-hacs)**, a Home Assistant integration for small desk displays. I reverse-engineered a legacy Smart Weather Clock and [added support for it](https://github.com/adrienbrault/geekmagic-hacs/pull/188).

## What I work with

| Area | Tools |
| --- | --- |
| Classic ABAP | Dialog programming, BAdIs, ALV, RICEFW objects |
| S/4HANA | CDS views, RAP, OData, Fiori Elements |
| SAP CRM | WebUI, BSP, BOL |
| Platform | SAP BTP |

I've worked on SAP projects in automotive, banking, property, heavy equipment, energy, retail and telecoms.

## House rules

- Everything here is written from scratch for this account. No client code, no client data.
- `sy-subrc` gets checked. Every time.
- If it only works in DEV, it doesn't work.
