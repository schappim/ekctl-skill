# ekctl Scripting Examples

Advanced automation patterns for ekctl.

## Date Generation

### Dynamic date variables
```bash
# Current timestamps
NOW=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
TODAY=$(date -u +"%Y-%m-%dT00:00:00Z")
TOMORROW=$(date -u -v+1d +"%Y-%m-%dT00:00:00Z")
YESTERDAY=$(date -u -v-1d +"%Y-%m-%dT00:00:00Z")

# Relative dates
NEXT_WEEK=$(date -u -v+7d +"%Y-%m-%dT00:00:00Z")
NEXT_MONTH=$(date -u -v+1m +"%Y-%m-%dT00:00:00Z")
END_OF_MONTH=$(date -u -v+1m -v1d -v-1d +"%Y-%m-%dT23:59:59Z")
END_OF_YEAR=$(date -u -v12m -v31d +"%Y-%m-%dT23:59:59Z")

# Specific time today
TODAY_9AM=$(date -u +"%Y-%m-%dT09:00:00Z")
TODAY_5PM=$(date -u +"%Y-%m-%dT17:00:00Z")
```

### Time zone handling
```bash
# Local time to UTC (macOS)
# If you need 9am local time as UTC:
LOCAL_9AM=$(date -j -f "%Y-%m-%d %H:%M:%S" "2026-01-15 09:00:00" +"%Y-%m-%dT%H:%M:%SZ")

# With explicit offset (AEST = +10:00)
START_AEST="2026-01-15T09:00:00+10:00"
```

## Calendar Discovery

### Find calendar by name
```bash
# Get ID of calendar named "Work"
WORK_ID=$(ekctl list calendars | jq -r '.calendars[] | select(.title == "Work") | .id')

# Get ID of reminder list named "Groceries"
GROCERIES_ID=$(ekctl list calendars | jq -r '.calendars[] | select(.title == "Groceries" and .type == "reminder") | .id')
```

### List only event calendars
```bash
ekctl list calendars | jq '.calendars[] | select(.type == "event")'
```

### List only reminder lists
```bash
ekctl list calendars | jq '.calendars[] | select(.type == "reminder")'
```

### Find calendars that allow modifications
```bash
ekctl list calendars | jq '.calendars[] | select(.allowsModifications == true)'
```

## Event Queries

### Today's events
```bash
TODAY=$(date -u +"%Y-%m-%dT00:00:00Z")
TOMORROW=$(date -u -v+1d +"%Y-%m-%dT00:00:00Z")
ekctl list events --calendar work --from "$TODAY" --to "$TOMORROW"
```

### This week's events
```bash
# Monday to Sunday
MONDAY=$(date -u -v-$(date +%u)d -v+1d +"%Y-%m-%dT00:00:00Z")
SUNDAY=$(date -u -v-$(date +%u)d -v+7d +"%Y-%m-%dT23:59:59Z")
ekctl list events --calendar work --from "$MONDAY" --to "$SUNDAY"
```

### Events with specific title (filter)
```bash
ekctl list events --calendar work --from "$TODAY" --to "$NEXT_MONTH" | \
  jq '.events[] | select(.title | contains("Meeting"))'
```

### Events at specific location
```bash
ekctl list events --calendar work --from "$TODAY" --to "$NEXT_MONTH" | \
  jq '.events[] | select(.location != null and (.location | contains("Room 301")))'
```

### All-day events only
```bash
ekctl list events --calendar work --from "$TODAY" --to "$NEXT_MONTH" | \
  jq '.events[] | select(.allDay == true)'
```

### Events with alarms
```bash
ekctl list events --calendar work --from "$TODAY" --to "$NEXT_MONTH" | \
  jq '.events[] | select(.hasAlarms == true)'
```

### Recurring events
```bash
ekctl list events --calendar work --from "$TODAY" --to "$NEXT_MONTH" | \
  jq '.events[] | select(.hasRecurrenceRules == true)'
```

## Output Formatting

### Event list as table
```bash
ekctl list events --calendar work --from "$TODAY" --to "$NEXT_WEEK" | \
  jq -r '.events[] | "\(.startDate | split("T")[0]) \(.startDate | split("T")[1] | split("Z")[0]) - \(.title)"'
```

### Export events to CSV
```bash
ekctl list events --calendar work --from "2026-01-01T00:00:00Z" --to "2026-12-31T23:59:59Z" | \
  jq -r '["Title","Start","End","Location"], (.events[] | [.title, .startDate, .endDate, .location // ""]) | @csv'
```

### Export reminders to CSV
```bash
ekctl list reminders --list personal --completed false | \
  jq -r '["Title","Due Date","Priority","Notes"], (.reminders[] | [.title, .dueDate // "No due date", .priority, .notes // ""]) | @csv'
```

### Pretty-print event summary
```bash
ekctl list events --calendar work --from "$TODAY" --to "$TOMORROW" | \
  jq -r '.events[] | "📅 \(.title)\n   Time: \(.startDate) - \(.endDate)\n   Location: \(.location // "None")\n"'
```

## Reminder Queries

### Overdue reminders
```bash
NOW=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
ekctl list reminders --list personal --completed false | \
  jq --arg now "$NOW" '.reminders[] | select(.dueDate != null and .dueDate < $now)'
```

### High priority reminders
```bash
ekctl list reminders --list personal --completed false | \
  jq '.reminders[] | select(.priority == 1)'
```

### Reminders due today
```bash
TODAY=$(date -u +"%Y-%m-%dT00:00:00Z")
TOMORROW=$(date -u -v+1d +"%Y-%m-%dT00:00:00Z")
ekctl list reminders --list personal --completed false | \
  jq --arg today "$TODAY" --arg tomorrow "$TOMORROW" \
  '.reminders[] | select(.dueDate != null and .dueDate >= $today and .dueDate < $tomorrow)'
```

### Count incomplete reminders
```bash
ekctl list reminders --list personal --completed false | jq '.count'
```

## Batch Operations

### Create multiple events
```bash
# From a loop
for day in 15 16 17 18 19; do
  ekctl add event \
    --calendar work \
    --title "Daily Standup" \
    --start "2026-01-${day}T09:00:00Z" \
    --end "2026-01-${day}T09:15:00Z"
done
```

### Create events from JSON file
```bash
# events.json:
# [
#   {"title": "Meeting 1", "start": "2026-01-15T10:00:00Z", "end": "2026-01-15T11:00:00Z"},
#   {"title": "Meeting 2", "start": "2026-01-16T14:00:00Z", "end": "2026-01-16T15:00:00Z"}
# ]

cat events.json | jq -c '.[]' | while read event; do
  TITLE=$(echo "$event" | jq -r '.title')
  START=$(echo "$event" | jq -r '.start')
  END=$(echo "$event" | jq -r '.end')
  ekctl add event --calendar work --title "$TITLE" --start "$START" --end "$END"
done
```

### Complete all reminders in a list
```bash
ekctl list reminders --list groceries --completed false | \
  jq -r '.reminders[].id' | \
  while read id; do
    ekctl complete reminder "$id"
  done
```

## Integration Patterns

### Sync with external service
```bash
# Example: Create events from API response
curl -s "https://api.example.com/meetings" | \
  jq -c '.meetings[]' | \
  while read meeting; do
    TITLE=$(echo "$meeting" | jq -r '.subject')
    START=$(echo "$meeting" | jq -r '.startTime')
    END=$(echo "$meeting" | jq -r '.endTime')
    ekctl add event --calendar work --title "$TITLE" --start "$START" --end "$END"
  done
```

### Daily summary script
```bash
#!/bin/bash
# daily-summary.sh

TODAY=$(date -u +"%Y-%m-%dT00:00:00Z")
TOMORROW=$(date -u -v+1d +"%Y-%m-%dT00:00:00Z")

echo "=== Today's Events ==="
ekctl list events --calendar work --from "$TODAY" --to "$TOMORROW" | \
  jq -r '.events[] | "• \(.startDate | split("T")[1] | split("Z")[0] | split(":")[0:2] | join(":")) - \(.title)"'

echo ""
echo "=== Pending Reminders ==="
ekctl list reminders --list personal --completed false | \
  jq -r '.reminders[] | "• \(.title)\(.dueDate | if . then " (due: " + (. | split("T")[0]) + ")" else "" end)"'
```

### Error handling in scripts
```bash
#!/bin/bash
set -e

result=$(ekctl add event --calendar work --title "Test" --start "2026-01-15T10:00:00Z" --end "2026-01-15T11:00:00Z")
status=$(echo "$result" | jq -r '.status')

if [ "$status" = "error" ]; then
  error=$(echo "$result" | jq -r '.error')
  echo "Failed to create event: $error" >&2
  exit 1
fi

event_id=$(echo "$result" | jq -r '.event.id')
echo "Created event: $event_id"
```

## Alias Setup Script

Quick setup for common calendars:
```bash
#!/bin/bash
# setup-aliases.sh

echo "Setting up ekctl aliases..."

# Find and alias common calendars
ekctl list calendars | jq -r '.calendars[] | "\(.title)|\(.id)|\(.type)"' | while IFS='|' read title id type; do
  case "$title" in
    "Work"|"work")
      ekctl alias set work "$id"
      echo "✓ Set alias 'work' for $title"
      ;;
    "Personal"|"personal"|"Home")
      if [ "$type" = "event" ]; then
        ekctl alias set personal "$id"
        echo "✓ Set alias 'personal' for $title"
      else
        ekctl alias set reminders "$id"
        echo "✓ Set alias 'reminders' for $title"
      fi
      ;;
    "Grocery"|"Groceries"|"Shopping")
      ekctl alias set groceries "$id"
      echo "✓ Set alias 'groceries' for $title"
      ;;
  esac
done

echo ""
echo "Current aliases:"
ekctl alias list | jq -r '.aliases[] | "  \(.name) → \(.id)"'
```
