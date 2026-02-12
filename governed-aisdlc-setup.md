# Setup Guide: Governed Repository with AI SDLC

## Quick Start

### 1. Install Dependencies
```bash
npm install --save-dev \
  @types/node \
  typescript \
  ts-node \
  jest \
  @types/jest \
  eslint \
  prettier \
  husky \
  lint-staged \
  js-yaml \
  @types/js-yaml \
  glob \
  docx \
  markdown-it

# Install governance tools
npm install --save-dev \
  npm-audit-html \
  dependency-cruiser \
  madge
```

### 2. Initialize Governance Structure
```bash
# Create directory structure
mkdir -p .github/governance
mkdir -p .github/scripts
mkdir -p .github/copilot
mkdir -p .github/workflows

# Copy governance policies
cp governance-templates/* .github/governance/
```

### 3. Setup Git Hooks
```bash
# Initialize husky
npx husky-init && npm install

# Add pre-push hook
cat > .husky/pre-push << 'EOF'
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

echo "🔍 Running PR governance checks..."
npm run pr-check
EOF

chmod +x .husky/pre-push

# Add pre-commit hook
cat > .husky/pre-commit << 'EOF'
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npx lint-staged
EOF

chmod +x .husky/pre-commit
```

### 4. Configure Package.json
```json
{
  "scripts": {
    "pr-check": "ts-node .github/scripts/pre-push-validation.ts",
    "pr-check:coverage": "ts-node .github/scripts/check-coverage.ts",
    "pr-check:security": "ts-node .github/scripts/security-scan.ts",
    "pr-check:breaking": "ts-node .github/scripts/detect-breaking-changes.ts",
    "pr-check:docs": "ts-node .github/scripts/check-documentation.ts",
    
    "test": "jest",
    "test:unit": "jest --testPathPattern=tests/unit",
    "test:integration": "jest --testPathPattern=tests/integration",
    "test:e2e": "playwright test",
    "test:coverage": "jest --coverage",
    "test:watch": "jest --watch",
    
    "lint": "eslint src/**/*.ts",
    "lint:fix": "eslint src/**/*.ts --fix",
    "format": "prettier --write src/**/*.ts",
    "format:check": "prettier --check src/**/*.ts",
    "type-check": "tsc --noEmit",
    
    "security:audit": "npm audit --audit-level=moderate",
    "security:scan": "ts-node .github/scripts/security-scan.ts",
    
    "deps:check": "npm outdated",
    "deps:update": "npm update",
    "deps:audit": "npm audit",
    
    "generate:word": "ts-node .github/scripts/generate-word-doc.ts"
  },
  
  "lint-staged": {
    "*.ts": [
      "eslint --fix",
      "prettier --write",
      "jest --bail --findRelatedTests"
    ]
  },
  
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "pre-push": "npm run pr-check"
    }
  }
}
```

### 5. Create Governance Policy Files

#### Coverage Policy
```yaml
# .github/governance/coverage-policy.yml
coverage:
  minimum_threshold: 80
  critical_paths_threshold: 100
  check_types:
    - unit
    - integration
  fail_below: 75
  warn_below: 80
  
  critical_paths:
    - src/services/**/*.ts
    - src/repositories/**/*.ts
    - src/controllers/**/*.ts
  
  exemptions:
    - src/**/*.interface.ts
    - src/**/*.d.ts
    - src/migrations/**/*
    - src/**/*.mock.ts
```

#### Security Policy
```yaml
# .github/governance/security-policy.yml
security:
  dependency_scanning: true
  secret_scanning: true
  code_scanning: true
  
  blocked_packages:
    - lodash  # Use lodash-es for tree-shaking
    - moment  # Use date-fns or dayjs (smaller bundle)
    
  vulnerable_patterns:
    - "eval("
    - "innerHTML"
    - "dangerouslySetInnerHTML"
    - "Function("
    - "new Function"
    - "document.write"
    
  required_security_headers:
    - X-Content-Type-Options: nosniff
    - X-Frame-Options: DENY
    - X-XSS-Protection: 1; mode=block
    - Content-Security-Policy
    - Strict-Transport-Security
  
  environment_variables:
    never_commit:
      - API_KEY
      - SECRET
      - PASSWORD
      - TOKEN
      - PRIVATE_KEY
      
  sql_injection_check: true
  xss_check: true
  csrf_check: true
```

#### Breaking Changes Policy
```yaml
# .github/governance/breaking-changes-policy.yml
breaking_changes:
  detect:
    - api_endpoint_changes
    - database_schema_changes
    - environment_variable_changes
    - public_interface_changes
    - major_dependency_updates
  
  require_migration_plan: true
  require_backward_compatibility_period: true
  minimum_notice_period_days: 30
  
  api_versioning:
    strategy: url_versioning  # /v1/, /v2/
    deprecation_header: X-API-Deprecated
    sunset_header: Sunset
  
  database_migrations:
    require_rollback: true
    require_testing: true
    require_backup_plan: true
  
  semver_enforcement:
    major: breaking_changes_allowed
    minor: backward_compatible_features_only
    patch: bug_fixes_only
```

#### Documentation Policy
```yaml
# .github/governance/documentation-policy.yml
documentation:
  required_files:
    - README.md
    - CHANGELOG.md
    - docs/api/README.md
    
  readme_sections:
    - Installation
    - Configuration
    - Usage Examples
    - API Reference
    - Contributing
    - License
    
  api_documentation:
    format: openapi_3.0
    require_examples: true
    require_error_codes: true
    
  code_documentation:
    require_jsdoc: true
    jsdoc_tags:
      - "@param"
      - "@returns"
      - "@throws"
      - "@example"
      
  changelog:
    format: keep_a_changelog
    categories:
      - Added
      - Changed
      - Deprecated
      - Removed
      - Fixed
      - Security
      
  migration_guides:
    required_for: breaking_changes
    template: docs/templates/migration-guide.md
```

### 6. Create Validation Scripts

#### Check Coverage Script
```typescript
// .github/scripts/check-coverage.ts
import { readFileSync, existsSync } from 'fs';
import * as yaml from 'js-yaml';

interface CoverageSummary {
  total: {
    lines: { pct: number };
    statements: { pct: number };
    functions: { pct: number };
    branches: { pct: number };
  };
  [key: string]: any;
}

function checkCoverage() {
  console.log('📊 Checking test coverage...\n');
  
  // Load policy
  const policy = yaml.load(
    readFileSync('.github/governance/coverage-policy.yml', 'utf8')
  ) as any;
  
  // Read coverage summary
  if (!existsSync('coverage/coverage-summary.json')) {
    console.error('❌ Coverage report not found. Run: npm run test:coverage');
    process.exit(1);
  }
  
  const summary: CoverageSummary = JSON.parse(
    readFileSync('coverage/coverage-summary.json', 'utf8')
  );
  
  const totalCoverage = summary.total.lines.pct;
  const minCoverage = policy.coverage.minimum_threshold;
  const failBelow = policy.coverage.fail_below;
  const warnBelow = policy.coverage.warn_below;
  
  console.log(`Overall Coverage: ${totalCoverage.toFixed(2)}%`);
  console.log(`Minimum Required: ${minCoverage}%`);
  console.log(`Fail Threshold: ${failBelow}%`);
  console.log();
  
  // Check overall coverage
  if (totalCoverage < failBelow) {
    console.error(`❌ FAIL: Coverage ${totalCoverage}% is below ${failBelow}%`);
    console.error('   Add more tests to meet the minimum threshold.\n');
    process.exit(1);
  }
  
  if (totalCoverage < warnBelow) {
    console.warn(`⚠️  WARNING: Coverage ${totalCoverage}% is below recommended ${warnBelow}%`);
    console.warn('   Consider adding more tests.\n');
  } else {
    console.log(`✅ Coverage meets minimum threshold\n`);
  }
  
  // Check critical paths
  const criticalPaths = policy.coverage.critical_paths;
  let criticalPathsPass = true;
  
  for (const path of criticalPaths) {
    // Find matching files in coverage summary
    const matchingFiles = Object.keys(summary).filter(
      file => file !== 'total' && file.match(path.replace('**', '.*'))
    );
    
    for (const file of matchingFiles) {
      const fileCoverage = summary[file].lines.pct;
      const criticalThreshold = policy.coverage.critical_paths_threshold;
      
      if (fileCoverage < criticalThreshold) {
        console.error(`❌ Critical path ${file}: ${fileCoverage}% (need ${criticalThreshold}%)`);
        criticalPathsPass = false;
      }
    }
  }
  
  if (!criticalPathsPass) {
    console.error('\n❌ Critical paths do not meet coverage requirements');
    process.exit(1);
  }
  
  console.log('✅ All coverage checks passed!\n');
}

checkCoverage();
```

#### Security Scan Script
```typescript
// .github/scripts/security-scan.ts
import { execSync } from 'child_process';
import { readFileSync, readdirSync } from 'fs';
import { join } from 'path';
import * as yaml from 'js-yaml';

function scanForSecurityIssues() {
  console.log('🔒 Scanning for security issues...\n');
  
  const policy = yaml.load(
    readFileSync('.github/governance/security-policy.yml', 'utf8')
  ) as any;
  
  let issuesFound = 0;
  
  // 1. Check for vulnerable patterns
  console.log('Checking for vulnerable code patterns...');
  const vulnerablePatterns = policy.security.vulnerable_patterns;
  const files = getAllSourceFiles('src');
  
  for (const file of files) {
    const content = readFileSync(file, 'utf8');
    const lines = content.split('\n');
    
    lines.forEach((line, index) => {
      for (const pattern of vulnerablePatterns) {
        if (line.includes(pattern)) {
          console.error(`❌ ${file}:${index + 1} - Dangerous pattern: ${pattern}`);
          issuesFound++;
        }
      }
    });
  }
  
  // 2. Check for hardcoded secrets
  console.log('\nChecking for hardcoded secrets...');
  const secretPatterns = [
    /password\s*=\s*["'][^"']+["']/i,
    /api[_-]?key\s*=\s*["'][^"']+["']/i,
    /secret\s*=\s*["'][^"']+["']/i,
    /token\s*=\s*["'][^"']+["']/i,
    /private[_-]?key\s*=\s*["'][^"']+["']/i
  ];
  
  for (const file of files) {
    const content = readFileSync(file, 'utf8');
    const lines = content.split('\n');
    
    lines.forEach((line, index) => {
      for (const pattern of secretPatterns) {
        if (pattern.test(line) && !line.includes('process.env')) {
          console.error(`❌ ${file}:${index + 1} - Possible hardcoded secret`);
          console.error(`   Line: ${line.trim()}`);
          issuesFound++;
        }
      }
    });
  }
  
  // 3. Run npm audit
  console.log('\nRunning npm audit...');
  try {
    execSync('npm audit --audit-level=moderate --json', {
      stdio: 'pipe',
      encoding: 'utf8'
    });
    console.log('✅ No vulnerabilities found in dependencies');
  } catch (error: any) {
    const audit = JSON.parse(error.stdout);
    const vulns = audit.metadata.vulnerabilities;
    
    if (vulns.critical > 0 || vulns.high > 0) {
      console.error(`❌ Found ${vulns.critical} critical and ${vulns.high} high severity vulnerabilities`);
      console.error('   Run: npm audit fix');
      issuesFound += vulns.critical + vulns.high;
    }
  }
  
  // 4. Check for blocked packages
  console.log('\nChecking for blocked packages...');
  const packageJson = JSON.parse(readFileSync('package.json', 'utf8'));
  const allDeps = {
    ...packageJson.dependencies,
    ...packageJson.devDependencies
  };
  
  const blockedPackages = policy.security.blocked_packages;
  for (const pkg of blockedPackages) {
    if (allDeps[pkg]) {
      console.error(`❌ Blocked package found: ${pkg}`);
      issuesFound++;
    }
  }
  
  console.log();
  if (issuesFound > 0) {
    console.error(`❌ Found ${issuesFound} security issues`);
    process.exit(1);
  }
  
  console.log('✅ No security issues found!\n');
}

function getAllSourceFiles(dir: string): string[] {
  const files: string[] = [];
  
  function traverse(currentPath: string) {
    const items = readdirSync(currentPath, { withFileTypes: true });
    
    for (const item of items) {
      const fullPath = join(currentPath, item.name);
      
      if (item.isDirectory()) {
        if (!item.name.startsWith('.') && item.name !== 'node_modules') {
          traverse(fullPath);
        }
      } else if (item.name.endsWith('.ts') || item.name.endsWith('.js')) {
        files.push(fullPath);
      }
    }
  }
  
  traverse(dir);
  return files;
}

scanForSecurityIssues();
```

#### Detect Breaking Changes Script
```typescript
// .github/scripts/detect-breaking-changes.ts
import { execSync } from 'child_process';
import { readFileSync } from 'fs';
import * as yaml from 'js-yaml';

function detectBreakingChanges() {
  console.log('💥 Detecting breaking changes...\n');
  
  const policy = yaml.load(
    readFileSync('.github/governance/breaking-changes-policy.yml', 'utf8')
  ) as any;
  
  const changedFiles = getChangedFiles();
  const breakingChanges: string[] = [];
  
  // 1. Check API changes
  const apiFiles = changedFiles.filter(f => 
    f.includes('controller') || 
    f.includes('routes') || 
    f.includes('api')
  );
  
  if (apiFiles.length > 0) {
    console.log('⚠️  API files changed:');
    apiFiles.forEach(f => console.log(`   - ${f}`));
    breakingChanges.push('API modifications');
  }
  
  // 2. Check database migrations
  const migrations = changedFiles.filter(f => 
    f.includes('migration') || 
    f.includes('schema')
  );
  
  if (migrations.length > 0) {
    console.log('\n⚠️  Database migrations found:');
    migrations.forEach(f => console.log(`   - ${f}`));
    breakingChanges.push('Database schema changes');
    
    // Check for rollback
    for (const migration of migrations) {
      const content = readFileSync(migration, 'utf8');
      if (!content.includes('down') && !content.includes('revert')) {
        console.error(`❌ Migration ${migration} missing rollback function`);
        process.exit(1);
      }
    }
  }
  
  // 3. Check environment variables
  if (changedFiles.includes('.env.example')) {
    const diff = getFileDiff('.env.example');
    const removed = diff.filter(l => l.startsWith('-') && l.includes('=')).length;
    
    if (removed > 0) {
      console.log(`\n⚠️  Environment variables removed: ${removed}`);
      breakingChanges.push('Environment variable changes');
    }
  }
  
  // 4. Check package.json for major updates
  if (changedFiles.includes('package.json')) {
    const majorUpdates = detectMajorDependencyUpdates();
    if (majorUpdates.length > 0) {
      console.log('\n⚠️  Major dependency updates:');
      majorUpdates.forEach(u => console.log(`   - ${u}`));
      breakingChanges.push('Major dependency updates');
    }
  }
  
  console.log();
  
  if (breakingChanges.length > 0) {
    console.log(`Found ${breakingChanges.length} potential breaking changes:`);
    breakingChanges.forEach(c => console.log(`   - ${c}`));
    console.log();
    
    // Check for required documentation
    if (policy.breaking_changes.require_migration_plan) {
      if (!changedFiles.includes('docs/migration-guide.md')) {
        console.error('❌ Migration guide required for breaking changes');
        process.exit(1);
      }
    }
    
    if (!changedFiles.includes('CHANGELOG.md')) {
      console.error('❌ CHANGELOG.md must be updated for breaking changes');
      process.exit(1);
    }
    
    console.log('⚠️  Breaking changes detected - ensure documentation is complete\n');
  } else {
    console.log('✅ No breaking changes detected\n');
  }
}

function getChangedFiles(): string[] {
  try {
    const output = execSync('git diff --name-only HEAD origin/main', {
      encoding: 'utf8'
    });
    return output.split('\n').filter(f => f.length > 0);
  } catch {
    return [];
  }
}

function getFileDiff(file: string): string[] {
  try {
    const diff = execSync(`git diff HEAD origin/main -- ${file}`, {
      encoding: 'utf8'
    });
    return diff.split('\n');
  } catch {
    return [];
  }
}

function detectMajorDependencyUpdates(): string[] {
  const diff = getFileDiff('package.json');
  const updates: string[] = [];
  
  for (const line of diff) {
    if (line.startsWith('-') && line.includes('"')) {
      const match = line.match(/"([^"]+)":\s*"([^"]+)"/);
      if (match) {
        const [, name, oldVersion] = match;
        const newLine = diff.find(l => 
          l.startsWith('+') && l.includes(`"${name}"`)
        );
        
        if (newLine) {
          const newMatch = newLine.match(/"([^"]+)":\s*"([^"]+)"/);
          if (newMatch) {
            const [, , newVersion] = newMatch;
            
            const oldMajor = oldVersion.split('.')[0].replace(/\D/g, '');
            const newMajor = newVersion.split('.')[0].replace(/\D/g, '');
            
            if (oldMajor !== newMajor) {
              updates.push(`${name} (${oldVersion} → ${newVersion})`);
            }
          }
        }
      }
    }
  }
  
  return updates;
}

detectBreakingChanges();
```

### 7. VS Code Integration

Create `.vscode/settings.json`:
```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  
  "files.exclude": {
    "**/node_modules": true,
    "**/coverage": true,
    "**/.git": true
  },
  
  "search.exclude": {
    "**/node_modules": true,
    "**/coverage": true
  },
  
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true,
  
  "github.copilot.enable": {
    "*": true
  },
  
  "github.copilot.advanced": {
    "debug.overrideEngine": "gpt-4",
    "inlineSuggestCount": 3
  }
}
```

### 8. Test the Setup

```bash
# Run all governance checks
npm run pr-check

# Should output:
# 🔍 Running PR Governance Validation...
# 
# 📊 Checking test coverage...
# ✅ Overall coverage: 85%
#
# 🔒 Scanning for security issues...
# ✅ No security issues found!
#
# 💥 Checking for breaking changes...
# ✅ No breaking changes detected
#
# ✅ PR VALIDATION PASSED - Ready to merge
```

## Usage Workflow

1. **Write code in VS Code**
2. **Copilot provides real-time suggestions**
3. **Save files** (auto-format and lint)
4. **Run local check**: `npm run pr-check`
5. **Fix any issues** identified
6. **Commit and push** (pre-push hook runs validation)
7. **PR auto-created** if all checks pass
8. **GitHub Actions** validates again
9. **Merge** after approval

Your repository is now fully governed with automated quality gates! 🎉