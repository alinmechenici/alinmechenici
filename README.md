# RailsCRM

A modern, lightweight Customer Relationship Management (CRM) system built with Ruby on Rails, HTMX, and pure CSS. No heavy JavaScript frameworks—just fast, interactive experiences with minimal complexity.

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Ruby 3.3+** | Programming language |
| **Rails 7.1+** | Web application framework |
| **HTMX** | Dynamic interactions without JavaScript frameworks |
| **PostgreSQL** | Primary database |
| **CSS** | Custom styling with CSS variables and flexbox/grid |
| **Turbo** | SPA-like navigation (part of Hotwire) |
| **Stimulus** | Minimal JavaScript for complex interactions |

---

## Features

### Core CRM Modules

#### Contacts Management
- Create, edit, and delete contacts
- Contact categorization (lead, prospect, customer, partner)
- Custom fields support
- Import/Export (CSV, vCard)
- Merge duplicate contacts
- Activity timeline per contact

#### Companies/Organizations
- Company profiles with hierarchies
- Associate multiple contacts per company
- Track company size, industry, revenue
- Parent/subsidiary relationships

#### Deals Pipeline
- Kanban board view (drag-and-drop with HTMX)
- Customizable pipeline stages
- Deal value and probability tracking
- Win/loss analytics
- Expected close dates

#### Tasks & Activities
- Task assignment and due dates
- Activity logging (calls, emails, meetings)
- Calendar integration
- Reminders and notifications
- Recurring tasks

#### Communications
- Email integration (send/receive)
- Email templates with variables
- Call logging
- Meeting scheduling
- Communication history timeline

### Additional Features

- **Dashboard** - Real-time metrics and charts
- **Search** - Global search with instant results (HTMX)
- **Tags** - Flexible tagging system across all entities
- **Notes** - Rich text notes with mentions
- **File Attachments** - Document storage per entity
- **Audit Log** - Track all changes
- **User Roles** - Admin, Manager, Sales Rep, Viewer
- **Multi-tenancy** - Team/Organization support
- **API** - RESTful API for integrations
- **Reports** - Customizable reports and exports

---

## Project Structure

```
rails-crm/
├── app/
│   ├── assets/
│   │   └── stylesheets/
│   │       ├── application.css
│   │       ├── components/
│   │       │   ├── _buttons.css
│   │       │   ├── _cards.css
│   │       │   ├── _forms.css
│   │       │   ├── _modals.css
│   │       │   ├── _tables.css
│   │       │   ├── _pipeline.css
│   │       │   └── _navigation.css
│   │       ├── layouts/
│   │       │   ├── _sidebar.css
│   │       │   ├── _header.css
│   │       │   └── _dashboard.css
│   │       └── utilities/
│   │           ├── _variables.css
│   │           ├── _typography.css
│   │           └── _spacing.css
│   │
│   ├── controllers/
│   │   ├── application_controller.rb
│   │   ├── contacts_controller.rb
│   │   ├── companies_controller.rb
│   │   ├── deals_controller.rb
│   │   ├── tasks_controller.rb
│   │   ├── activities_controller.rb
│   │   ├── dashboard_controller.rb
│   │   ├── search_controller.rb
│   │   ├── tags_controller.rb
│   │   ├── notes_controller.rb
│   │   ├── reports_controller.rb
│   │   ├── settings_controller.rb
│   │   └── api/
│   │       └── v1/
│   │           ├── base_controller.rb
│   │           ├── contacts_controller.rb
│   │           ├── companies_controller.rb
│   │           └── deals_controller.rb
│   │
│   ├── models/
│   │   ├── user.rb
│   │   ├── team.rb
│   │   ├── contact.rb
│   │   ├── company.rb
│   │   ├── deal.rb
│   │   ├── pipeline.rb
│   │   ├── stage.rb
│   │   ├── task.rb
│   │   ├── activity.rb
│   │   ├── note.rb
│   │   ├── tag.rb
│   │   ├── tagging.rb
│   │   ├── attachment.rb
│   │   ├── custom_field.rb
│   │   ├── custom_field_value.rb
│   │   ├── email_template.rb
│   │   └── audit_log.rb
│   │
│   ├── views/
│   │   ├── layouts/
│   │   │   ├── application.html.erb
│   │   │   ├── _sidebar.html.erb
│   │   │   ├── _header.html.erb
│   │   │   ├── _flash.html.erb
│   │   │   └── _modal.html.erb
│   │   ├── contacts/
│   │   │   ├── index.html.erb
│   │   │   ├── show.html.erb
│   │   │   ├── new.html.erb
│   │   │   ├── edit.html.erb
│   │   │   ├── _form.html.erb
│   │   │   ├── _contact.html.erb
│   │   │   ├── _list.html.erb
│   │   │   └── _timeline.html.erb
│   │   ├── companies/
│   │   ├── deals/
│   │   │   ├── index.html.erb
│   │   │   ├── _pipeline.html.erb
│   │   │   ├── _stage.html.erb
│   │   │   └── _deal_card.html.erb
│   │   ├── tasks/
│   │   ├── dashboard/
│   │   │   ├── index.html.erb
│   │   │   ├── _metrics.html.erb
│   │   │   ├── _recent_activities.html.erb
│   │   │   └── _upcoming_tasks.html.erb
│   │   ├── search/
│   │   │   └── _results.html.erb
│   │   └── shared/
│   │       ├── _pagination.html.erb
│   │       ├── _empty_state.html.erb
│   │       ├── _loading.html.erb
│   │       └── _confirm_dialog.html.erb
│   │
│   ├── javascript/
│   │   ├── application.js
│   │   └── controllers/
│   │       ├── pipeline_controller.js
│   │       ├── modal_controller.js
│   │       ├── dropdown_controller.js
│   │       └── chart_controller.js
│   │
│   ├── helpers/
│   │   ├── application_helper.rb
│   │   ├── contacts_helper.rb
│   │   ├── deals_helper.rb
│   │   └── dashboard_helper.rb
│   │
│   └── services/
│       ├── contact_importer.rb
│       ├── deal_mover.rb
│       ├── search_service.rb
│       ├── report_generator.rb
│       └── email_sender.rb
│
├── config/
│   ├── routes.rb
│   ├── database.yml
│   └── initializers/
│       └── htmx.rb
│
├── db/
│   ├── migrate/
│   └── seeds.rb
│
├── lib/
│   └── tasks/
│       ├── import.rake
│       └── reports.rake
│
├── spec/
│   ├── models/
│   ├── controllers/
│   ├── system/
│   └── factories/
│
├── Gemfile
├── Procfile
├── docker-compose.yml
└── README.md
```

---

## Database Schema

### Core Tables

```ruby
# db/migrate/001_create_users.rb
create_table :users do |t|
  t.string :email, null: false
  t.string :password_digest
  t.string :first_name
  t.string :last_name
  t.string :role, default: 'sales_rep'  # admin, manager, sales_rep, viewer
  t.references :team, foreign_key: true
  t.timestamps
end

# db/migrate/002_create_teams.rb
create_table :teams do |t|
  t.string :name, null: false
  t.string :subdomain
  t.jsonb :settings, default: {}
  t.timestamps
end

# db/migrate/003_create_contacts.rb
create_table :contacts do |t|
  t.string :first_name
  t.string :last_name
  t.string :email
  t.string :phone
  t.string :mobile
  t.string :job_title
  t.string :status, default: 'lead'  # lead, prospect, customer, churned
  t.string :source                    # website, referral, cold_call, etc.
  t.text :address
  t.string :city
  t.string :state
  t.string :country
  t.string :postal_code
  t.date :birthday
  t.text :description
  t.jsonb :custom_fields, default: {}
  t.references :company, foreign_key: true
  t.references :owner, foreign_key: { to_table: :users }
  t.references :team, foreign_key: true
  t.datetime :last_contacted_at
  t.timestamps
end

# db/migrate/004_create_companies.rb
create_table :companies do |t|
  t.string :name, null: false
  t.string :website
  t.string :industry
  t.string :phone
  t.integer :employees_count
  t.decimal :annual_revenue, precision: 15, scale: 2
  t.text :address
  t.string :city
  t.string :state
  t.string :country
  t.text :description
  t.jsonb :custom_fields, default: {}
  t.references :parent_company, foreign_key: { to_table: :companies }
  t.references :owner, foreign_key: { to_table: :users }
  t.references :team, foreign_key: true
  t.timestamps
end

# db/migrate/005_create_pipelines.rb
create_table :pipelines do |t|
  t.string :name, null: false
  t.boolean :is_default, default: false
  t.references :team, foreign_key: true
  t.timestamps
end

# db/migrate/006_create_stages.rb
create_table :stages do |t|
  t.string :name, null: false
  t.integer :position
  t.integer :probability, default: 0  # 0-100%
  t.string :stage_type, default: 'open'  # open, won, lost
  t.references :pipeline, foreign_key: true
  t.timestamps
end

# db/migrate/007_create_deals.rb
create_table :deals do |t|
  t.string :name, null: false
  t.decimal :value, precision: 15, scale: 2
  t.string :currency, default: 'USD'
  t.date :expected_close_date
  t.datetime :closed_at
  t.string :lost_reason
  t.text :description
  t.jsonb :custom_fields, default: {}
  t.references :stage, foreign_key: true
  t.references :pipeline, foreign_key: true
  t.references :contact, foreign_key: true
  t.references :company, foreign_key: true
  t.references :owner, foreign_key: { to_table: :users }
  t.references :team, foreign_key: true
  t.timestamps
end

# db/migrate/008_create_tasks.rb
create_table :tasks do |t|
  t.string :title, null: false
  t.text :description
  t.string :task_type, default: 'todo'  # todo, call, email, meeting
  t.string :priority, default: 'normal'  # low, normal, high, urgent
  t.datetime :due_at
  t.datetime :completed_at
  t.boolean :is_recurring, default: false
  t.string :recurrence_pattern
  t.references :taskable, polymorphic: true  # Contact, Company, or Deal
  t.references :assignee, foreign_key: { to_table: :users }
  t.references :creator, foreign_key: { to_table: :users }
  t.references :team, foreign_key: true
  t.timestamps
end

# db/migrate/009_create_activities.rb
create_table :activities do |t|
  t.string :activity_type, null: false  # note, email, call, meeting, status_change
  t.text :content
  t.jsonb :metadata, default: {}
  t.references :activitable, polymorphic: true
  t.references :user, foreign_key: true
  t.references :team, foreign_key: true
  t.timestamps
end

# db/migrate/010_create_tags.rb
create_table :tags do |t|
  t.string :name, null: false
  t.string :color, default: '#6366f1'
  t.references :team, foreign_key: true
  t.timestamps
end

create_table :taggings do |t|
  t.references :tag, foreign_key: true
  t.references :taggable, polymorphic: true
  t.timestamps
end

# db/migrate/011_create_notes.rb
create_table :notes do |t|
  t.text :content
  t.references :notable, polymorphic: true
  t.references :user, foreign_key: true
  t.timestamps
end

# db/migrate/012_create_attachments.rb
create_table :attachments do |t|
  t.string :filename
  t.string :content_type
  t.integer :file_size
  t.string :file_path
  t.references :attachable, polymorphic: true
  t.references :user, foreign_key: true
  t.timestamps
end
```

---

## Setup & Installation

### Prerequisites

- Ruby 3.3+
- Rails 7.1+
- PostgreSQL 14+
- Node.js 18+ (for asset compilation)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/rails-crm.git
cd rails-crm

# Install dependencies
bundle install

# Setup database
rails db:create db:migrate db:seed

# Start the server
bin/dev
```

### Environment Variables

Create a `.env` file in the root directory:

```env
# Database
DATABASE_URL=postgres://user:pass@localhost/rails_crm_development

# Application
RAILS_ENV=development
SECRET_KEY_BASE=your-secret-key
RAILS_MASTER_KEY=your-master-key

# Email (for production)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=your-email
SMTP_PASSWORD=your-password

# Storage (for file uploads)
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_BUCKET=your-bucket
AWS_REGION=us-east-1
```

### Docker Setup

```bash
# Build and run with Docker Compose
docker-compose up --build

# Run migrations
docker-compose exec web rails db:migrate

# Access the app at http://localhost:3000
```

---

## Routes

```ruby
# config/routes.rb
Rails.application.routes.draw do
  root 'dashboard#index'

  # Authentication
  resource :session, only: [:new, :create, :destroy]
  resources :registrations, only: [:new, :create]

  # Main Resources
  resources :contacts do
    member do
      get :timeline
      post :merge
    end
    collection do
      get :search
      post :import
      get :export
    end
  end

  resources :companies do
    resources :contacts, only: [:index], controller: 'companies/contacts'
    member do
      get :hierarchy
    end
  end

  resources :deals do
    member do
      patch :move_stage
      patch :mark_won
      patch :mark_lost
    end
    collection do
      get :pipeline
      get :forecast
    end
  end

  resources :pipelines do
    resources :stages, except: [:index, :show] do
      patch :reorder, on: :collection
    end
  end

  resources :tasks do
    member do
      patch :complete
      patch :reopen
    end
    collection do
      get :calendar
      get :overdue
    end
  end

  resources :activities, only: [:index, :create]
  resources :notes
  resources :tags

  # Dashboard & Reports
  get 'dashboard', to: 'dashboard#index'
  get 'dashboard/metrics', to: 'dashboard#metrics'

  resources :reports, only: [:index, :show] do
    collection do
      get :sales
      get :pipeline
      get :activities
    end
  end

  # Search
  get 'search', to: 'search#index'
  get 'search/quick', to: 'search#quick'

  # Settings
  namespace :settings do
    resource :profile, only: [:show, :update]
    resource :team, only: [:show, :update]
    resources :users
    resources :custom_fields
    resources :email_templates
  end

  # API
  namespace :api do
    namespace :v1 do
      resources :contacts
      resources :companies
      resources :deals
      resources :tasks
    end
  end
end
```

---

## HTMX Integration Examples

### Inline Editing

```erb
<!-- app/views/contacts/_contact.html.erb -->
<div id="contact-<%= contact.id %>" class="contact-card">
  <h3
    hx-get="<%= edit_contact_path(contact, field: 'name') %>"
    hx-trigger="click"
    hx-target="this"
    hx-swap="outerHTML"
    class="editable">
    <%= contact.full_name %>
  </h3>
</div>
```

### Live Search

```erb
<!-- app/views/search/_form.html.erb -->
<input
  type="search"
  name="q"
  placeholder="Search contacts, companies, deals..."
  hx-get="<%= search_quick_path %>"
  hx-trigger="keyup changed delay:300ms"
  hx-target="#search-results"
  hx-indicator="#search-spinner"
  class="search-input">

<div id="search-results"></div>
<div id="search-spinner" class="htmx-indicator">
  <span class="spinner"></span>
</div>
```

### Pipeline Drag & Drop

```erb
<!-- app/views/deals/_pipeline.html.erb -->
<div class="pipeline">
  <% @stages.each do |stage| %>
    <div class="stage"
         id="stage-<%= stage.id %>"
         hx-post="<%= reorder_deals_path %>"
         hx-trigger="htmx:afterSwap"
         hx-vals='{"stage_id": "<%= stage.id %>"}'>

      <h3><%= stage.name %></h3>

      <div class="deals" data-stage-id="<%= stage.id %>">
        <%= render stage.deals %>
      </div>
    </div>
  <% end %>
</div>
```

### Modal Forms

```erb
<!-- Trigger button -->
<button
  hx-get="<%= new_contact_path %>"
  hx-target="#modal-content"
  hx-trigger="click"
  data-action="modal#open">
  Add Contact
</button>

<!-- Modal container -->
<div id="modal" class="modal" data-controller="modal">
  <div class="modal-backdrop" data-action="click->modal#close"></div>
  <div id="modal-content" class="modal-content"></div>
</div>
```

### Infinite Scroll

```erb
<!-- app/views/contacts/index.html.erb -->
<div id="contacts-list">
  <%= render @contacts %>

  <% if @contacts.next_page %>
    <div hx-get="<%= contacts_path(page: @contacts.next_page) %>"
         hx-trigger="revealed"
         hx-swap="afterend"
         hx-select="#contacts-list > *">
      <span class="loading">Loading more...</span>
    </div>
  <% end %>
</div>
```

---

## CSS Architecture

### CSS Variables

```css
/* app/assets/stylesheets/utilities/_variables.css */
:root {
  /* Colors */
  --color-primary: #6366f1;
  --color-primary-dark: #4f46e5;
  --color-secondary: #64748b;
  --color-success: #22c55e;
  --color-warning: #f59e0b;
  --color-danger: #ef4444;

  /* Neutrals */
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-border: #e2e8f0;
  --color-text: #1e293b;
  --color-text-muted: #64748b;

  /* Spacing */
  --space-xs: 0.25rem;
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2rem;
  --space-2xl: 3rem;

  /* Typography */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;

  /* Border Radius */
  --radius-sm: 0.25rem;
  --radius-md: 0.5rem;
  --radius-lg: 0.75rem;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-normal: 300ms ease;
}

/* Dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #0f172a;
    --color-surface: #1e293b;
    --color-border: #334155;
    --color-text: #f1f5f9;
    --color-text-muted: #94a3b8;
  }
}
```

### Component Examples

```css
/* app/assets/stylesheets/components/_buttons.css */
.btn {
  display: inline-flex;
  align-items: center;
  gap: var(--space-sm);
  padding: var(--space-sm) var(--space-md);
  font-size: var(--text-sm);
  font-weight: 500;
  border-radius: var(--radius-md);
  border: 1px solid transparent;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.btn-primary {
  background: var(--color-primary);
  color: white;
}

.btn-primary:hover {
  background: var(--color-primary-dark);
}

.btn-secondary {
  background: var(--color-surface);
  border-color: var(--color-border);
  color: var(--color-text);
}

.btn-danger {
  background: var(--color-danger);
  color: white;
}

/* app/assets/stylesheets/components/_cards.css */
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  padding: var(--space-lg);
  box-shadow: var(--shadow-sm);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-md);
}

.card-title {
  font-size: var(--text-lg);
  font-weight: 600;
  color: var(--color-text);
}

/* app/assets/stylesheets/components/_pipeline.css */
.pipeline {
  display: flex;
  gap: var(--space-md);
  overflow-x: auto;
  padding: var(--space-md);
  min-height: 70vh;
}

.stage {
  flex: 0 0 300px;
  background: var(--color-bg);
  border-radius: var(--radius-lg);
  padding: var(--space-md);
}

.stage-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-md);
  padding-bottom: var(--space-sm);
  border-bottom: 2px solid var(--color-border);
}

.deal-card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: var(--space-md);
  margin-bottom: var(--space-sm);
  cursor: grab;
  transition: box-shadow var(--transition-fast);
}

.deal-card:hover {
  box-shadow: var(--shadow-md);
}

.deal-card.dragging {
  opacity: 0.5;
  cursor: grabbing;
}
```

---

## Gemfile

```ruby
source 'https://rubygems.org'

ruby '3.3.0'

# Core
gem 'rails', '~> 7.1'
gem 'pg', '~> 1.5'
gem 'puma', '~> 6.4'
gem 'bootsnap', require: false

# Frontend
gem 'propshaft'           # Asset pipeline
gem 'importmap-rails'     # JavaScript modules
gem 'turbo-rails'         # Hotwire Turbo
gem 'stimulus-rails'      # Hotwire Stimulus

# Authentication & Authorization
gem 'bcrypt', '~> 3.1'
gem 'pundit', '~> 2.3'

# Database & Models
gem 'pg_search'           # Full-text search
gem 'pagy'                # Pagination
gem 'friendly_id'         # Slugs
gem 'acts_as_list'        # Sortable lists
gem 'paper_trail'         # Audit trail

# Background Jobs
gem 'sidekiq', '~> 7.2'
gem 'sidekiq-scheduler'

# File Storage
gem 'active_storage_validations'
gem 'image_processing'
gem 'aws-sdk-s3'

# API
gem 'jbuilder'
gem 'rack-cors'

# Utilities
gem 'faker'               # Seed data
gem 'chartkick'           # Charts
gem 'groupdate'           # Date grouping for charts
gem 'csv'                 # CSV import/export

group :development, :test do
  gem 'debug'
  gem 'rspec-rails'
  gem 'factory_bot_rails'
  gem 'dotenv-rails'
end

group :development do
  gem 'web-console'
  gem 'rack-mini-profiler'
  gem 'annotate'
  gem 'bullet'            # N+1 query detection
  gem 'brakeman'          # Security analysis
  gem 'rubocop-rails-omakase', require: false
end

group :test do
  gem 'capybara'
  gem 'selenium-webdriver'
  gem 'shoulda-matchers'
  gem 'vcr'
  gem 'webmock'
end
```

---

## Testing

```bash
# Run all tests
bundle exec rspec

# Run specific test types
bundle exec rspec spec/models
bundle exec rspec spec/controllers
bundle exec rspec spec/system

# Run with coverage
COVERAGE=true bundle exec rspec

# Linting
bundle exec rubocop
bundle exec brakeman
```

### Example Test

```ruby
# spec/models/contact_spec.rb
require 'rails_helper'

RSpec.describe Contact, type: :model do
  describe 'validations' do
    it { should validate_presence_of(:first_name) }
    it { should validate_presence_of(:email) }
    it { should allow_value('test@example.com').for(:email) }
  end

  describe 'associations' do
    it { should belong_to(:company).optional }
    it { should belong_to(:owner).class_name('User') }
    it { should have_many(:deals) }
    it { should have_many(:tasks) }
    it { should have_many(:activities) }
  end

  describe '#full_name' do
    it 'returns first and last name' do
      contact = build(:contact, first_name: 'John', last_name: 'Doe')
      expect(contact.full_name).to eq('John Doe')
    end
  end
end
```

---

## Deployment

### Production Checklist

- [ ] Set `RAILS_ENV=production`
- [ ] Configure PostgreSQL connection
- [ ] Set `SECRET_KEY_BASE`
- [ ] Configure SMTP for emails
- [ ] Set up Sidekiq for background jobs
- [ ] Configure S3/storage for file uploads
- [ ] Enable SSL/TLS
- [ ] Set up monitoring (Sentry, NewRelic)
- [ ] Configure CDN for assets

### Deploy to Render/Railway

```bash
# Build command
bundle install && rails assets:precompile && rails db:migrate

# Start command
bundle exec puma -C config/puma.rb
```

### Docker Production

```dockerfile
FROM ruby:3.3-alpine

WORKDIR /app

RUN apk add --no-cache build-base postgresql-dev nodejs npm

COPY Gemfile Gemfile.lock ./
RUN bundle config set --local deployment 'true' && \
    bundle install

COPY . .

RUN SECRET_KEY_BASE=dummy rails assets:precompile

EXPOSE 3000

CMD ["bundle", "exec", "puma", "-C", "config/puma.rb"]
```

---

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- [HTMX](https://htmx.org/) - High power tools for HTML
- [Ruby on Rails](https://rubyonrails.org/) - Web application framework
- [Hotwire](https://hotwired.dev/) - HTML over the wire

---

Built with Ruby on Rails, HTMX, and CSS
