# 📚 Library Management System

A modern, feature-rich Library Management System built with Java Swing, featuring an intuitive GUI with dark/light theme support.

## 🌟 Features

### 📖 Book Management

- ✅ Add, Edit, and Delete books
- 🔍 Search books by title or author
- 📊 Track total quantity and available copies
- 👍 Like your favorite books
- 📑 View book details (Title, Author, ISBN, Category, Quantity)

### 👥 Member Management

- ✅ Add, Edit, and Delete members
- 📧 Store member information (Name, Email, Phone)
- 📅 Track membership dates
- 👤 Complete member profile management

### 📤 Issue & Return System

- 📤 Issue books to members
- 📥 Return books functionality
- 📅 Track issue dates and due dates
- ⏰ Automatic overdue book detection
- 📊 Status tracking (Issued/Returned)

### 📊 Dashboard Analytics

- 📈 Real-time statistics:
  - Total Books count
  - Available Books
  - Currently Issued Books
  - Total Members
  - Unique Book Titles
  - Overdue Books count
- 🎨 Color-coded stat cards
- 🔄 Refresh button for live updates

### 🎨 Modern UI/UX

- 🌓 **Auto Dark/Light Theme Toggle**
  - Automatic system theme detection
  - Manual theme switching with toggle button
  - Consistent theming across all components
- 🎯 Nimbus Look & Feel for modern appearance
- 📱 Responsive design with proper spacing
- 🖱️ Hover effects on buttons and cards
- 🎨 Professional color scheme
- 📊 Styled tables with alternating row colors

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK) 8 or higher
- Java Runtime Environment (JRE)

### Installation

1. **Clone or download the project:**

   ```bash
   cd /path/to/BasicTaLibraryManagementSystem
   ```

2. **Compile the program:**

   ```bash
   javac LibraryManagementSystem.java
   ```

3. **Run the application:**
   ```bash
   java LibraryManagementSystem
   ```

## 📖 How to Use

### 1. Books Management

#### Add a Book

1. Navigate to the "📚 Books" tab
2. Click the "➕ Add Book" button
3. Fill in the book details:
   - Title (Required)
   - Author (Required)
   - ISBN
   - Category
   - Quantity
4. Click "Save"

#### Edit a Book

1. Select a book from the table
2. Click "✏️ Edit Book"
3. Modify the details
4. Click "Save"

#### Delete a Book

1. Select a book from the table
2. Click "🗑️ Delete Book"
3. Confirm the deletion

#### Search for Books

1. Click "🔍 Search" button
2. Enter book title or author name
3. View filtered results
4. Click "🔄 Refresh" to see all books again

#### Like a Book

1. Select a book from the table
2. Click "👍 Like" button
3. The likes counter increments

### 2. Members Management

#### Add a Member

1. Navigate to the "👥 Members" tab
2. Click "➕ Add Member"
3. Enter member information:
   - Name (Required)
   - Email
   - Phone
4. Click "Save"

#### Edit/Delete Member

- Similar process to Books management

### 3. Issue & Return Books

#### Issue a Book

1. Navigate to the "📖 Issue/Return" tab
2. Click "📤 Issue Book"
3. Enter:
   - Book ID (from Books tab)
   - Member ID (from Members tab)
   - Days to Return (default: 14 days)
4. Click "Issue"

#### Return a Book

1. Select an issued book from the table
2. Click "📥 Return Book"
3. The book's availability will be updated automatically

### 4. Dashboard

- View comprehensive statistics at a glance
- Monitor library performance
- Track overdue books
- Click "🔄 Refresh Dashboard" to update statistics

### 5. Theme Toggle

- Click the "🌙 Dark" or "☀️ Light" button in the top-right corner
- Theme applies to entire application
- Preferences persist during session

## 🎨 Color Scheme

### Light Theme

- Background: Light Gray (#ECF0F1)
- Header: Dark Blue-Gray (#34495E)
- Success: Green (#27AE60)
- Info: Blue (#3498DB)
- Danger: Red (#E74C3C)
- Warning: Orange (#F39C12)

### Dark Theme

- Background: Dark Gray (#2D2D2D)
- Header: Almost Black (#191919)
- Text: Light Gray (#DCDCDC)
- Accents: Same vibrant colors as light theme

## 📊 Sample Data

The application comes pre-loaded with sample data:

### Books

- The Great Gatsby by F. Scott Fitzgerald
- To Kill a Mockingbird by Harper Lee
- 1984 by George Orwell
- Java Programming by James Gosling
- Clean Code by Robert C. Martin

### Members

- John Doe
- Jane Smith
- Bob Johnson

## 🛠️ Technical Details

### Architecture

- **Language:** Java
- **GUI Framework:** Java Swing
- **Design Pattern:** MVC-inspired structure
- **Data Storage:** In-memory (ArrayList)

### Key Components

- `Book` class: Stores book information
- `Member` class: Stores member information
- `IssuedBook` class: Tracks book circulation
- Theme management system
- Table styling and rendering
- Dialog management

### Features Implementation

- Dynamic table updates
- Search functionality with filtering
- Date tracking with SimpleDateFormat
- Automatic ID generation
- Input validation
- Confirmation dialogs for destructive actions

## 🔒 Data Validation

- Required fields are validated before saving
- Numeric inputs are checked (Book ID, Member ID, Quantity)
- Availability is verified before issuing books
- Duplicate prevention for critical operations

## 🐛 Error Handling

- User-friendly error messages
- Input validation with clear feedback
- Graceful handling of edge cases
- Confirmation dialogs for deletions

## 📝 Future Enhancements

Potential features for future versions:

- 💾 Database integration (MySQL/PostgreSQL)
- 📧 Email notifications for overdue books
- 📱 Mobile responsive web version
- 📄 PDF report generation
- 🔐 User authentication and authorization
- 📈 Advanced analytics and charts
- 🔔 Fine management system
- 📚 Book reservation system
- 🖼️ Book cover image support
- 📤 Import/Export functionality (CSV, Excel)

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 🙏 Acknowledgments

- Java Swing documentation
- Modern UI/UX design principles
- Open source community

## 📞 Support

For issues, questions, or suggestions:

- Open an issue in the repository
- Contact the development team

## 🔄 Version History

### Version 1.0.0 (Current)

- ✅ Basic CRUD operations for Books and Members
- ✅ Issue and Return system
- ✅ Dashboard with statistics
- ✅ Dark/Light theme toggle
- ✅ Modern UI with Nimbus Look & Feel
- ✅ Search functionality
- ✅ Book likes feature
- ✅ Overdue tracking

---

**Happy Library Managing! 📚✨**
