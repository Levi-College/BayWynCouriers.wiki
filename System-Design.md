# Technical Architecture Summary
The BayWyn Couriers Management System is built using a decoupled, scalable architecture designed for high performance and maintainability.

* Design Pattern (MVVM): The application strictly follows the Model-View-ViewModel (MVVM) pattern. This ensures a clean separation of concerns:
> * Views: Defined in XAML for a modern, responsive user interface.
> * ViewModels: Act as the logic layer, utilising Data Binding to interact with the UI.
> * Models: Represent the core data structures (Jobs, Clients, Couriers).

* Reactive UI Logic: State management is handled through the INotifyPropertyChanged interface. This allows the UI to automatically refresh in real-time as data changes within the ViewModels without requiring manual DOM manipulation or UI refreshes.

* Command Pattern: Interaction logic is encapsulated using RelayCommands. This allows UI elements (like Buttons) to be bound directly to ViewModel methods, facilitating easier unit testing and code reusability.

* Data Persistence: The system utilises an MS SQL Server relational database. Data access is managed through specialised methods using T-SQL, ensuring data integrity, transactional safety (via SqlTransaction), and complex filtering (such as soft-deletion logic).

* Resource Management: To maintain visual consistency and professional branding, the application utilises a centralised Theming System. Global styles, colours, and control templates are stored in external ResourceDictionaries, allowing for rapid UI updates across the entire platform from a single source.

# System Stack
* Framework: .NET / WPF (Windows Presentation Foundation)
* Architecture: MVVM (Model-View-ViewModel)
* Database: Microsoft SQL Server
* Data Communication: Two-way Data Binding / PropertyChanged
* Input Handling: Command Pattern (RelayCommand)
* Styling: XAML Resource Dictionaries
