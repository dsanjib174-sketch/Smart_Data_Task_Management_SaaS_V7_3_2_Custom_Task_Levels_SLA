# Smart Data Task Management SaaS V7.3.2

## Custom Task Completion Levels & SLA

This upgrade preserves the V7.3.1 real-data analytics architecture and adds unlimited, task-specific completion levels for both Smart Data internal users and client users.

### Main features
- Unlimited custom levels per task
- Level-wise assignee, description, completion criteria and SLA
- Sequential workflow
- Email, phone, message, WhatsApp, meeting, visit, follow-up, quotation and confirmation activity tracking
- Evidence/reference requirement
- Approval/rejection workflow
- Level-wise SLA breach recording
- Overall task progress calculation
- Smart Data internal tasks and client tasks supported
- Tenant isolation preserved
- Cancelled tasks remain outside performance calculations

### Deployment
```bash
npm install
npx prisma generate
npx prisma db push
npm run seed
npm start
```

For an existing development database, back up data first. Use `npx prisma db push --accept-data-loss` only after reviewing Prisma's warning.
