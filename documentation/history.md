docker exec -i rwayve_postgres_dev psql -U wayve_user -d wayve_dev <<'EOF'
ALTER TABLE organization_members DROP CONSTRAINT IF EXISTS organization_members_role_chk;
ALTER TABLE organization_members ADD CONSTRAINT organization_members_role_chk CHECK (
    role IN ('owner', 'super_admin', 'admin', 'security', 'billing', 'developer', 'support', 'member', 'guest')
);
ALTER TABLE platform_members DROP CONSTRAINT IF EXISTS platform_members_role_chk;
ALTER TABLE platform_members ADD CONSTRAINT platform_members_role_chk CHECK (
    role IN ('owner', 'super_admin', 'admin', 'security', 'billing', 'developer', 'support', 'member', 'guest')
);
EOF

./scripts/seed_rbac_users.sh


git add frontend/src/emails/emails.css && git commit -m "Fix email row overlap on narrow viewport" && git push && ./scripts/deploy.sh