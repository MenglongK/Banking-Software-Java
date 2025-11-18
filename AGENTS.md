# AGENTS.md - Banking Software Development Log

## Project Overview
A Java-based banking software system implementing OOP principles with inheritance, featuring multiple account types and ATM card functionality.

## Recent Changes and Updates

### Initial Release (October 16, 2025)
**Commit:** `fbb789b` - "finalize update"

#### Core Banking System Implementation

**Account Management** (`Account.java`)
- Base account class with core banking operations
- Implemented deposit/withdrawal functionality with validation
- Balance checking and transaction management
- Used `BigDecimal` for precise monetary calculations
- Added date tracking with `LocalDate` for account creation

**Saving Account** (`SavingAccount.java`)
- Extends `Account` class using inheritance
- Interest rate calculation based on account age
- Interest calculated at 7% for accounts older than 1 year
- Overridden methods for customized deposit/withdrawal behavior
- Enhanced balance display with interest information

**Payroll Account** (`PayrollAccount.java`)
- Extends `Account` class for salary management
- Automatic tax deduction (20% rate) on deposits
- Tax calculation using `BigDecimal` with proper rounding
- Customized balance display showing tax rate

**ATM Card System** (`Card.java`)
- PIN-based authentication system
- Card expiration validation
- Withdrawal overlimit protection (max $1000)
- Login retry mechanism for incorrect PIN entries

**ATM Interface** (`ATM.java`)
- User-friendly console menu system
- Options for different account types
- Standard banking operations display
- "Wife Bank" branding implementation

**Main Application** (`Main.java`)
- Interactive console-based banking system
- Multi-account support (Saving & Payroll)
- ATM card integration
- Menu-driven interface with nested operations
- Real-time transaction processing

#### Technical Highlights
- **OOP Principles:** Inheritance, encapsulation, polymorphism
- **Data Precision:** `BigDecimal` for financial calculations
- **Date Management:** `LocalDate` and `Period` for time-based calculations
- **Input Handling:** Scanner-based user input with validation
- **Package Structure:** `kh.edu.istad.classandobject.oop.inheritance.bankaccount`

#### Key Features Implemented
1. **Multi-Account Support**
   - Saving accounts with interest calculation
   - Payroll accounts with automatic tax deduction

2. **ATM Card Integration**
   - PIN security validation
   - Expiration date checking
   - Withdrawal limits enforcement

3. **Transaction Validation**
   - Insufficient balance checks
   - Positive amount validation
   - Overlimit protection

4. **User Experience**
   - Interactive console interface
   - Clear transaction feedback
   - Formatted output with separators

## Project Statistics
- **Total Files:** 6 Java files
- **Total Lines Added:** 350 lines
- **Classes:** 6 (Account, SavingAccount, PayrollAccount, Card, ATM, Main)

## Architecture
```
Account (Base Class)
├── SavingAccount (Interest-bearing accounts)
└── PayrollAccount (Tax-deducting accounts)

Card (ATM Card functionality)
ATM (User Interface)
Main (Application Entry Point)
```

## Future Considerations
- Transaction history tracking
- Multiple card support per account
- Database integration for persistence
- Enhanced security features
- Multi-user concurrent access
- Account transfer functionality
- Statement generation

---
*Last Updated: 2025-11-18*
*Based on commit: fbb789b (October 16, 2025)*
