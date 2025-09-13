# Nottie - Modern Note Taking App Design

## 1. Overview

Nottie is a modern note-taking application built with React and shadcn/ui that allows users to create, organize, and manage notes within customizable folders. The application features a clean, intuitive interface with a sidebar for folder navigation and a main content area for note creation and editing.

### Key Features

- Create, edit, and delete notes
- Organize notes into folders
- Modern UI with shadcn components
- Responsive design for all devices
- Rich text editing capabilities
- Search functionality

## 2. Technology Stack & Dependencies

- **Frontend Framework**: React 18+
- **UI Library**: shadcn/ui (built on Radix UI and Tailwind CSS)
- **State Management**: React Context API
- **Routing**: React Router v6
- **Rich Text Editor**: TipTap or Lexical
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Icons**: Lucide React

## 3. Component Architecture

### Component Hierarchy

```
App
├── Sidebar
│   ├── FolderList
│   │   ├── FolderItem
│   │   └── NewFolderButton
│   └── SearchBar
├── MainContent
│   ├── NoteList
│   │   ├── NoteItem
│   │   └── NewNoteButton
│   └── NoteEditor
│       ├── NoteHeader
│       ├── NoteToolbar
│       └── RichTextEditor
└── Header
    ├── AppTitle
    └── UserControls
```

### Component Definitions

#### App

Root component that manages the overall application state and layout.

#### Sidebar

Navigation container that displays folders and search functionality.

- Props:
  - folders: Array of folder objects
  - activeFolder: Currently selected folder
  - onSelectFolder: Function to handle folder selection
  - onCreateFolder: Function to create a new folder

#### FolderList

Displays a list of all folders with options to create new ones.

- Props:
  - folders: Array of folder objects
  - activeFolder: Currently selected folder
  - onSelectFolder: Function to handle folder selection
  - onCreateFolder: Function to create a new folder

#### FolderItem

Represents a single folder in the sidebar.

- Props:
  - folder: Folder object
  - isActive: Boolean indicating if this is the selected folder
  - onSelect: Function to handle selection

#### MainContent

Container for notes display and editing.

- Props:
  - activeFolder: Currently selected folder
  - notes: Array of notes in the active folder

#### NoteList

Displays notes in the current folder.

- Props:
  - notes: Array of note objects
  - activeNote: Currently selected note
  - onSelectNote: Function to handle note selection
  - onCreateNote: Function to create a new note

#### NoteItem

Represents a single note in the list view.

- Props:
  - note: Note object
  - isActive: Boolean indicating if this is the selected note
  - onSelect: Function to handle selection

#### NoteEditor

Rich text editor for creating and editing notes.

- Props:
  - note: Note object to edit
  - onSave: Function to save note changes
  - onDelete: Function to delete the note

## 4. Data Models

### Folder

```typescript
interface Folder {
  id: string;
  name: string;
  createdAt: Date;
  updatedAt: Date;
}
```

### Note

```typescript
interface Note {
  id: string;
  title: string;
  content: string;
  folderId: string;
  createdAt: Date;
  updatedAt: Date;
  tags: string[];
}
```

## 5. State Management

The application will use React Context API for state management with the following structure:

### Global State

- folders: Folder[]
- notes: Note[]
- activeFolderId: string | null
- activeNoteId: string | null

### Actions

- createFolder(name: string)
- updateFolder(id: string, name: string)
- deleteFolder(id: string)
- createNote(folderId: string, title: string)
- updateNote(id: string, updates: Partial<Note>)
- deleteNote(id: string)
- setActiveFolder(id: string)
- setActiveNote(id: string)

## 6. Routing & Navigation

The application will use React Router for navigation:

- `/` - Redirects to first folder or creates default folder
- `/folders/:folderId` - Displays notes in the specified folder
- `/folders/:folderId/notes/:noteId` - Displays specific note in folder

## 7. UI/UX Design

### Color Palette

- Primary: Blue (#3b82f6)
- Secondary: Gray (#6b7280)
- Background: Light gray (#f9fafb)
- Surface: White (#ffffff)
- Text: Dark gray (#1f2937)

### Layout Structure

```
+----------------------------------------------------------+
| Header (App Title & User Controls)                     |
+-----------+----------------------------------------------+
|           |                                              |
| Sidebar   |  Main Content                                |
|           |                                              |
| - Folders |  - Notes List                                |
| - Search  |  - Note Editor                               |
|           |                                              |
+-----------+----------------------------------------------+
```

### Responsive Design

- Mobile: Stacked layout with collapsible sidebar
- Tablet: Sidebar and content side-by-side
- Desktop: Fixed sidebar with expanded content area

## 8. API Integration Layer

Since this is a client-side application, data will be persisted using localStorage with the following structure:

### Storage Schema

```json
{
  "folders": [
    {
      "id": "folder1",
      "name": "Personal",
      "createdAt": "2023-01-01T00:00:00.000Z",
      "updatedAt": "2023-01-01T00:00:00.000Z"
    }
  ],
  "notes": [
    {
      "id": "note1",
      "title": "Meeting Notes",
      "content": "Discussed project requirements...",
      "folderId": "folder1",
      "createdAt": "2023-01-01T00:00:00.000Z",
      "updatedAt": "2023-01-01T00:00:00.000Z",
      "tags": ["meeting", "work"]
    }
  ]
}
```

## 9. Testing Strategy

### Component Testing

- Unit tests for individual components using React Testing Library
- Mock context providers for state management testing
- Test key interactions (creating folders, notes, editing content)

### Integration Testing

- Test folder and note creation workflows
- Verify data persistence in localStorage
- Test responsive design across different viewports

### E2E Testing

- Cypress or Playwright for end-to-end user flows
- Test folder navigation and note editing
- Verify search functionality

## 10. Future Enhancements

- Cloud synchronization (Firebase, Supabase)
- Markdown support
- Note sharing capabilities
- Tag-based organization
- Dark mode toggle
- Note version history
- Collaboration features
