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

## 2. Project Initialization

To get started with the Nottie application, we'll initialize a new React project using Vite with TypeScript. This approach provides a fast development environment with modern tooling.

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn package manager

### Steps to Initialize

1. Create a new Vite project with React and TypeScript:

   ```bash
   npm create vite@latest . -- --template react-ts
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Install Tailwind CSS and related dependencies:

   ```bash
   npm install -D tailwindcss postcss autoprefixer
   npx tailwindcss init -p
   ```

4. Configure Tailwind CSS by editing `tailwind.config.js`:

   ```js
   /** @type {import('tailwindcss').Config} */
   export default {
     content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
     theme: {
       extend: {},
     },
     plugins: [],
   };
   ```

5. Replace the contents of `src/index.css` with Tailwind directives:

   ```css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```

6. Start the development server:
   ```bash
   npm run dev
   ```

## 2. Technology Stack & Dependencies

- **Frontend Framework**: React 18+
- **UI Library**: shadcn/ui (built on Radix UI and Tailwind CSS)
- **State Management**: React Context API
- **Routing**: React Router v6
- **Rich Text Editor**: TipTap or Lexical
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Icons**: Lucide React

## 3. Project Setup

After initializing the project with Vite, we need to set up shadcn/ui:

1. Install shadcn/ui dependencies:

   ```bash
   npm install lucide-react class-variance-authority clsx tailwind-merge
   ```

2. Initialize shadcn/ui:

   ```bash
   npx shadcn-ui@latest init
   ```

3. Configure the `components.json` file:

   ```json
   {
     "style": "default",
     "tailwind": {
       "config": "tailwind.config.js",
       "css": "src/index.css",
       "baseColor": "neutral",
       "cssVariables": true
     },
     "aliases": {
       "components": "@/components",
       "utils": "@/lib/utils"
     }
   }
   ```

4. Add necessary shadcn components:
   ```bash
   npx shadcn-ui@latest add button input card dialog form label separator sheet sidebar skeleton sonner textarea toolbar tooltip
   ```

## 4. Component Architecture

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

### Implementation Details

#### Sidebar Component

The Sidebar component will be responsible for displaying folders and providing navigation:

```tsx
// src/components/layout/Sidebar.tsx
import { FolderList } from "@/components/folders/FolderList";
import { SearchBar } from "@/components/common/SearchBar";
import { useApp } from "@/context/AppContext";

export function Sidebar() {
  const { folders, activeFolderId, setActiveFolder, createFolder } = useApp();

  return (
    <div className="w-64 bg-gray-50 border-r border-gray-200 flex flex-col h-full">
      <div className="p-4">
        <h1 className="text-xl font-bold text-gray-800">Nottie</h1>
      </div>

      <div className="px-4 mb-4">
        <SearchBar />
      </div>

      <div className="flex-1 overflow-y-auto">
        <FolderList
          folders={folders}
          activeFolderId={activeFolderId}
          onSelectFolder={setActiveFolder}
          onCreateFolder={createFolder}
        />
      </div>

      <div className="p-4 border-t border-gray-200">
        <button
          onClick={() => createFolder("New Folder")}
          className="w-full py-2 px-4 bg-blue-500 text-white rounded hover:bg-blue-600 transition-colors"
        >
          + New Folder
        </button>
      </div>
    </div>
  );
}
```

#### FolderList Component

The FolderList component will render a list of folders:

```tsx
// src/components/folders/FolderList.tsx
import { FolderItem } from "@/components/folders/FolderItem";
import { Folder } from "@/types";

interface FolderListProps {
  folders: Folder[];
  activeFolderId: string | null;
  onSelectFolder: (id: string | null) => void;
  onCreateFolder: (name: string) => void;
}

export function FolderList({
  folders,
  activeFolderId,
  onSelectFolder,
  onCreateFolder,
}: FolderListProps) {
  return (
    <div className="px-2">
      <div className="text-xs font-semibold text-gray-500 uppercase tracking-wider px-4 py-2">
        Folders
      </div>
      <div className="space-y-1">
        {folders.map((folder) => (
          <FolderItem
            key={folder.id}
            folder={folder}
            isActive={folder.id === activeFolderId}
            onSelect={() => onSelectFolder(folder.id)}
          />
        ))}
      </div>
    </div>
  );
}
```

#### FolderItem Component

The FolderItem component will render a single folder item:

```tsx
// src/components/folders/FolderItem.tsx
import { Folder } from "@/types"
import { Button } from "@/components/ui/button"
import { FolderIcon } from "lucide-react"

interface FolderItemProps {
  folder: Folder
  isActive: boolean
  onSelect: () => void
}

export function FolderItem({ folder, isActive, onSelect }: FolderItemProps) {
  return (
    <button
      onClick={onSelect}
      className={`w-full flex items-center space-x-2 px-4 py-2 rounded-lg text-left transition-colors ${isActive ? "bg-blue-100 text-blue-800" : "hover:bg-gray-100"}
    }
  >
      <FolderIcon className="w-4 h-4" />
      <span className="truncate">{folder.name}</span>
    </button>
  )
}
```

## 5. Data Models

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

### Type Definitions File

We'll create a dedicated file for our TypeScript types:

```typescript
// src/types/index.ts
export interface Folder {
  id: string;
  name: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface Note {
  id: string;
  title: string;
  content: string;
  folderId: string;
  createdAt: Date;
  updatedAt: Date;
  tags: string[];
}
```

## 6. Project Structure

The project will follow a standard React + Vite structure with additional organization for components and utilities:

```
src/
├── components/
│   ├── ui/                 # shadcn/ui components
│   ├── layout/             # Layout components (Header, Sidebar)
│   ├── folders/            # Folder-related components
│   ├── notes/              # Note-related components
│   └── common/             # Shared components
├── hooks/                  # Custom React hooks
├── lib/                    # Utility functions and helpers
├── context/                # React context providers
├── types/                  # TypeScript type definitions
├── styles/                 # Global styles and Tailwind config
├── App.tsx
├── main.tsx
└── index.css
```

## 7. Implementation Plan

1. Set up the basic project structure with Vite, React, and TypeScript
2. Configure Tailwind CSS and shadcn/ui
3. Implement the data models and localStorage persistence
4. Create the context for state management
5. Build the component hierarchy
6. Implement routing
7. Add rich text editing capabilities
8. Implement search functionality
9. Add responsive design
10. Test and refine the user experience

## 8. Getting Started with Implementation

### Step 1: Initialize the Project Structure

First, we'll create the basic file structure for our application:

```
src/
├── components/
│   ├── ui/
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   └── MainContent.tsx
│   ├── folders/
│   │   ├── FolderList.tsx
│   │   └── FolderItem.tsx
│   └── notes/
│       ├── NoteList.tsx
│       ├── NoteItem.tsx
│       └── NoteEditor.tsx
├── context/
│   └── AppContext.tsx
├── hooks/
│   └── useLocalStorage.ts
├── lib/
│   └── utils.ts
├── types/
│   └── index.ts
├── App.tsx
└── main.tsx
```

### Step 2: Create the Basic App Component

We'll start by creating a simple App component that renders our main layout:

```tsx
// src/App.tsx
import { Header } from "@/components/layout/Header";
import { Sidebar } from "@/components/layout/Sidebar";
import { MainContent } from "@/components/layout/MainContent";
import { AppProvider } from "@/context/AppContext";

function App() {
  return (
    <AppProvider>
      <div className="flex flex-col h-screen">
        <Header />
        <div className="flex flex-1 overflow-hidden">
          <Sidebar />
          <MainContent />
        </div>
      </div>
    </AppProvider>
  );
}

export default App;
```

## 8. State Management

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

### Implementation

We'll create an AppContext that manages the state and provides actions to manipulate it:

```tsx
// src/context/AppContext.tsx
import React, { createContext, useContext, useState, useEffect } from "react";
import { Folder, Note } from "@/types";

interface AppContextType {
  folders: Folder[];
  notes: Note[];
  activeFolderId: string | null;
  activeNoteId: string | null;
  createFolder: (name: string) => void;
  updateFolder: (id: string, name: string) => void;
  deleteFolder: (id: string) => void;
  createNote: (folderId: string, title: string) => void;
  updateNote: (id: string, updates: Partial<Note>) => void;
  deleteNote: (id: string) => void;
  setActiveFolder: (id: string | null) => void;
  setActiveNote: (id: string | null) => void;
}

const AppContext = createContext<AppContextType | undefined>(undefined);

export function AppProvider({ children }: { children: React.ReactNode }) {
  const [folders, setFolders] = useState<Folder[]>([]);
  const [notes, setNotes] = useState<Note[]>([]);
  const [activeFolderId, setActiveFolderId] = useState<string | null>(null);
  const [activeNoteId, setActiveNoteId] = useState<string | null>(null);

  // Load data from localStorage on initial render
  useEffect(() => {
    const savedFolders = localStorage.getItem("folders");
    const savedNotes = localStorage.getItem("notes");

    if (savedFolders) setFolders(JSON.parse(savedFolders));
    if (savedNotes) setNotes(JSON.parse(savedNotes));
  }, []);

  // Save data to localStorage whenever state changes
  useEffect(() => {
    localStorage.setItem("folders", JSON.stringify(folders));
  }, [folders]);

  useEffect(() => {
    localStorage.setItem("notes", JSON.stringify(notes));
  }, [notes]);

  const createFolder = (name: string) => {
    const newFolder: Folder = {
      id: Date.now().toString(),
      name,
      createdAt: new Date(),
      updatedAt: new Date(),
    };
    setFolders([...folders, newFolder]);
  };

  const updateFolder = (id: string, name: string) => {
    setFolders(
      folders.map((folder) =>
        folder.id === id ? { ...folder, name, updatedAt: new Date() } : folder
      )
    );
  };

  const deleteFolder = (id: string) => {
    setFolders(folders.filter((folder) => folder.id !== id));
    // Also delete all notes in this folder
    setNotes(notes.filter((note) => note.folderId !== id));
  };

  const createNote = (folderId: string, title: string) => {
    const newNote: Note = {
      id: Date.now().toString(),
      title,
      content: "",
      folderId,
      createdAt: new Date(),
      updatedAt: new Date(),
      tags: [],
    };
    setNotes([...notes, newNote]);
    setActiveNoteId(newNote.id);
  };

  const updateNote = (id: string, updates: Partial<Note>) => {
    setNotes(
      notes.map((note) =>
        note.id === id ? { ...note, ...updates, updatedAt: new Date() } : note
      )
    );
  };

  const deleteNote = (id: string) => {
    setNotes(notes.filter((note) => note.id !== id));
  };

  const setActiveFolder = (id: string | null) => {
    setActiveFolderId(id);
    // When changing folders, clear active note
    setActiveNoteId(null);
  };

  const value = {
    folders,
    notes,
    activeFolderId,
    activeNoteId,
    createFolder,
    updateFolder,
    deleteFolder,
    createNote,
    updateNote,
    deleteNote,
    setActiveFolder,
    setActiveNote: setActiveNoteId,
  };

  return <AppContext.Provider value={value}>{children}</AppContext.Provider>;
}

export function useApp() {
  const context = useContext(AppContext);
  if (context === undefined) {
    throw new Error("useApp must be used within an AppProvider");
  }
  return context;
}
```

## 9. Routing & Navigation

The application will use React Router for navigation:

- `/` - Redirects to first folder or creates default folder
- `/folders/:folderId` - Displays notes in the specified folder
- `/folders/:folderId/notes/:noteId` - Displays specific note in folder

## 10. UI/UX Design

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

## 11. API Integration Layer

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

## 12. Testing Strategy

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

## 13. Future Enhancements

- Cloud synchronization (Firebase, Supabase)
- Markdown support
- Note sharing capabilities
- Tag-based organization
- Dark mode toggle
- Note version history
- Collaboration features

## 14. Next Implementation Steps

1. Set up the basic Vite + React + TypeScript project
2. Configure Tailwind CSS and shadcn/ui
3. Create the project structure with directories and initial files
4. Implement the data models and context provider
5. Build the sidebar components (Sidebar, FolderList, FolderItem)
6. Implement the main content area components
7. Add routing with React Router
8. Implement the note editor with rich text capabilities
9. Add search functionality
10. Implement responsive design
11. Test and refine the user experience
