# Contributing to HEALTHBOX

Thank you for your interest in contributing to HEALTHBOX! This document provides guidelines and instructions for contributing to the project.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/your-username/healthbox.git
   cd healthbox
   ```
3. **Install dependencies**:
   ```bash
   npm install
   ```
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Workflow

### Making Changes

1. Make your changes in the appropriate files
2. Test your changes locally:
   ```bash
   npm run dev
   ```
3. Ensure code quality:
   - Follow existing code style
   - Add comments for complex logic
   - Use TypeScript types properly

### Code Style Guidelines

#### TypeScript/React

- Use functional components with hooks
- Prefer `const` over `let`
- Use TypeScript interfaces for props
- Follow the existing component structure
- Use descriptive variable and function names

**Example:**
```typescript
interface MedicationCardProps {
  name: string;
  dosage: string;
  frequency: string;
  onEdit: () => void;
}

export function MedicationCard({ name, dosage, frequency, onEdit }: MedicationCardProps) {
  // Component logic
}
```

#### Tailwind CSS

- Use Tailwind utility classes
- Follow the spacing and sizing patterns used in the project
- Prefer Tailwind classes over custom CSS
- Use responsive classes (sm:, md:, lg:) for responsive design

**Example:**
```tsx
<div className="p-4 bg-card rounded-lg hover:bg-accent transition-colors">
  <h3 className="text-lg font-medium mb-2">{title}</h3>
  <p className="text-sm text-muted-foreground">{description}</p>
</div>
```

#### File Organization

- **Components**: `/src/app/components/`
- **Pages**: `/src/app/pages/`
- **Utils**: `/src/app/utils/`
- **Types**: `/src/app/types.ts`
- **Contexts**: `/src/app/contexts/`

### Component Guidelines

1. **Keep components focused**: Each component should have a single responsibility
2. **Extract reusable logic**: Use custom hooks for shared logic
3. **Accessibility first**: Always include proper ARIA labels and keyboard support
4. **Mobile responsive**: Test on different screen sizes

### Testing Your Changes

Before submitting:

1. ✅ Test all affected features
2. ✅ Check responsive design on mobile/tablet/desktop
3. ✅ Verify accessibility (keyboard navigation, screen readers)
4. ✅ Test in different browsers (Chrome, Firefox, Safari)
5. ✅ Ensure no console errors or warnings

## Submitting Changes

### Commit Messages

Use clear, descriptive commit messages:

```bash
# Good examples
git commit -m "Add medication search functionality"
git commit -m "Fix: Resolve date picker timezone issue"
git commit -m "Update: Improve accessibility of settings page"

# Format: <type>: <description>
# Types: Add, Update, Fix, Remove, Refactor, Docs
```

### Pull Request Process

1. **Update documentation** if needed
2. **Describe your changes** in the PR description:
   - What problem does it solve?
   - What changes did you make?
   - How to test the changes?
3. **Link related issues** if applicable
4. **Wait for review** - maintainers will review your PR

### Pull Request Template

```markdown
## Description
Brief description of the changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Enhancement
- [ ] Documentation update

## Testing
How to test these changes:
1. Step 1
2. Step 2
3. Expected result

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Changes tested locally
- [ ] No console errors
- [ ] Responsive design verified
- [ ] Accessibility checked
```

## Feature Requests

To request a new feature:

1. **Check existing issues** to avoid duplicates
2. **Create a new issue** with:
   - Clear title
   - Detailed description
   - Use case / benefit
   - Possible implementation approach
3. **Label** as "enhancement" or "feature-request"

## Bug Reports

To report a bug:

1. **Check existing issues** first
2. **Create a new issue** with:
   - Clear title describing the bug
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Screenshots if applicable
   - Browser/OS information
3. **Label** as "bug"

### Bug Report Template

```markdown
## Bug Description
Clear description of the bug

## Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Screenshots
If applicable

## Environment
- Browser: [e.g., Chrome 120]
- OS: [e.g., Windows 11]
- Device: [e.g., Desktop, iPhone 12]
```

## Areas for Contribution

We welcome contributions in:

### High Priority
- 🐛 **Bug fixes** - Fix existing issues
- ♿ **Accessibility improvements** - Enhance ARIA labels, keyboard nav
- 📱 **Mobile responsiveness** - Improve mobile experience
- 🎨 **UI/UX enhancements** - Better user experience
- 📝 **Documentation** - Improve guides and comments

### Medium Priority
- ✨ **New features** - Add useful functionality
- 🎯 **Performance** - Optimize load times and rendering
- 🧪 **Testing** - Add tests for components
- 🌍 **Internationalization** - Multi-language support

### Advanced
- 🔌 **Backend integration** - Real API connections
- 📊 **Analytics** - Usage tracking and insights
- 🔐 **Security** - Enhanced security features
- ⚡ **Optimization** - Bundle size, code splitting

## Code Review Process

Maintainers will review PRs based on:

1. **Code quality**: Clean, readable, well-structured
2. **Functionality**: Works as intended, no bugs
3. **Design consistency**: Matches existing UI/UX patterns
4. **Accessibility**: Meets WCAG guidelines
5. **Performance**: No significant performance impact
6. **Documentation**: Updated if needed

## Community Guidelines

### Be Respectful

- Use welcoming and inclusive language
- Respect differing viewpoints and experiences
- Accept constructive criticism gracefully
- Focus on what's best for the community

### Be Collaborative

- Help others when you can
- Share knowledge and insights
- Be patient with newcomers
- Celebrate successes together

## Questions?

If you have questions:

1. Check the [README.md](README.md) and [SETUP.md](SETUP.md)
2. Search existing issues
3. Create a new issue with the "question" label
4. Reach out to maintainers

## License

By contributing to HEALTHBOX, you agree that your contributions will be licensed under the same license as the project.

---

**Thank you for contributing to HEALTHBOX! Together we can build better healthcare technology. 💊❤️**
