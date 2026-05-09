# Constants
PASS_MARK = 50
DISTINCTION_MARK = 75

def calculate_status(average):
    """Determines academic category and promotion eligibility."""
    if average >= DISTINCTION_MARK:
        status = "Distinction"
        # The requested promotion message
        promoted = "Congratulations! You have been promoted to the next Semester"
    elif average >= PASS_MARK:
        status = "Pass"
        promoted = "Congratulations! You have been promoted to the next Semester"
    else:
        status = "Needs Improvement"
        promoted = "Not Promoted"
    
    return status, promoted

def display_report(records):
    """Displays the final formatted table."""
    # Note: Column widths adjusted for the longer promotion message
    header = f"{'STUDENT NAME':<20} | {'ID':<10} | {'AVG':<6} | {'STATUS':<17} | {'SEMESTER STATUS'}"
    
    print("\n" + "=" * 110)
    print(header)
    print("-" * 110)
    
    for student in records:
        print(f"{student['name']:<20} | {student['id']:<10} | {student['avg']:<6.2f} | {student['status']:<17} | {student['promoted']}")
    
    print("=" * 110 + "\n")

def main():
    student_database = []
    
    print("--- IT Training Center: Semester Evaluation System ---")
    print("Enter 'exit' as the Student Name to finish.\n")
    
    while True:
        student_name = input("Enter Student Full Name (or 'exit'): ").strip()
        
        if student_name.lower() == 'exit':
            break
            
        student_id = input(f"Enter ID Number for {student_name}: ").strip()
        
        try:
            # Score collection for the 5 technical subjects
            mth = float(input("Computerized Mathematics score: "))
            prg = float(input("Programming score: "))
            sft = float(input("Software score: "))
            dbs = float(input("Database score: "))
            com = float(input("Communication score: "))
            
            # Processing: Calculate Average (Total / 5)
            avg = (mth + prg + sft + dbs + com) / 5
            
            # Get status and promotion message
            status, promoted = calculate_status(avg)
            
            # Store the record
            student_database.append({
                "name": student_name,
                "id": student_id,
                "avg": avg,
                "status": status,
                "promoted": promoted
            })
            
            # Immediate feedback for the user
            print(f"\n>>> {promoted} <<<\n")
            
        except ValueError:
            print("Error: Scores must be numbers. Please restart this entry.\n")

    # Final Summary Table
    if student_database:
        display_report(student_database)
    else:
        print("No student records were processed.")

if __name__ == "__main__":
    main()
