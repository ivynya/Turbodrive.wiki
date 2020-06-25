# Schemas

Turbodrive builds on and extends existing schemas provided by `classroom_v1` from the Google NodeJS API library.

## Turbo$Announcement

This schema extends `classroom_v1.Schema$Announcement` and adds a `read?` property. This property hides the announcement when acknowledged explicitly by the user.

## Turbo$CourseWork

This schema extends `classroom_v1.Schema$CourseWork` and adds a `read?` and a `submitted?` property. The `read?` property indicates if an assignment has been dismissed without submission. The `submitted?` property shows if an assignment has been submitted. These properties determine a difference in icon on the class page. If `submitted` is true, `read` must also be true.

## Turbo$CourseData

This schema combines `Turbo$CourseWork` and `Turbo$Announcement` as arrays into one object with an `[id: string]` to identify the course they belong to.

## Turbo$Course

This schema extends `classroom_v1.Schema$Course` with `rank?` and `hasUnread?` properties. `hasUnread?` determines if the notification icon should be shown on the navbar (true = shown, false = hidden). This is determined explicitly with announcements (all must be manually marked as read for the indicator to disappear) and implicitly with assignments (the user entering the class page will clear the indicator if all announcements are read). This behavior is subject to change.