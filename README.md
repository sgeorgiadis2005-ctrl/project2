Τίτλος 
[ΑΜ]_python_assignment.zip

Περιγραφή
Σε αυτή την εργασία αναλύουμε ένα σύνολο δεδομένων χρησιμοποιώντας Python, εξάγοντας 
σημαντικά συμπεράσματα και παρουσιάζοντάς τα μέσω επαγγελματικών οπτικοποιήσεων.

Επισκόπηση dataset

Δεδομένα
Τα δεδομένα του αρχείου είναι σε μορφή: object, int64, datetime64[ns], float64

Εγγραφές
2179 σειρές
9 στήλες

Βασικές μεταβλητές
InvoiceNo              
StockCode             
Description            
Quantity                
InvoiceDate   
UnitPrice            
CustomerID             
Country                
Type 

Σύνοψη βασικών ευρημάτων
1) Οι καταναλωτές προτιμούν μικρές ποσότητες προϊόντων ανά παραγγελία.
2) Τα προϊόντα λιανικής είναι γενικά πιο ακριβά από τα προϊόντα B2B.
3) Οι πωλήσεις αυξάνονται όταν η τιμή μονάδας είναι χαμηλή, με τα προϊόντα B2B να έχουν καλύτερες 
πωλήσεις από τα προϊόντα λιανικής.

Οδηγίες εκτέλεσης notebooks

1) Προαπαιτούμενα

VS Code εγκατεστημένο

Download VS Code

Python εγκατεστημένη (Συνιστάται 3.8+)

Download Python

VS Code Extensions:

Python (Microsoft)
Jupyter (Microsoft)

Άνοιξε το VS Code → Extensions (Ctrl+Shift+X) → αναζήτησε “Python” και “Jupyter” → Install

2) Δημιουργία ή άνοιγμα notebook

Δημιουργία νέου notebook:

Ctrl+Shift+P → πληκτρολόγησε Jupyter: Create New Notebook

Επιλογή Python interpreter (βλ. παρακάτω)

Άνοιγμα υπάρχοντος notebook:

File → Open File → επέλεξε .ipynb

Το notebook ανοίγει σε interactive περιβάλλον με cells

3) Επιλογή Python Interpreter / Kernel

Πάνω δεξιά στο notebook θα δεις kernel ή Python environment.

Κάνε click → επίλεξε την Python που έχει pandas, plotly, numpy κλπ.

Αν δεν υπάρχει, μπορείς να δημιουργήσεις virtual environment:

python -m venv myenv

και να εγκαταστήσεις πακέτα:

myenv\Scripts\activate  # Windows
source myenv/bin/activate  # Mac/Linux

pip install pandas plotly jupyter

4) Εκτέλεση cells

Run Cell: Πατήστε το κουμπί ▶ πάνω σε κάθε cell ή Shift+Enter

Run All Cells: Ctrl+Shift+Alt+Enter

Εκτέλεση σε σειρά: οι εντολές εκτελούνται από πάνω προς τα κάτω

5) Αποθήκευση και Export

File → Save → .ipynb

File → Export As → HTML / PDF για κοινή χρήση

Απαιτούμενες βιβλιοθήκες Python
pandas 
plotly 
jupyter
openpyxl

Εργαλεία AI που Χρησιμοποιήθηκαν

ChatGPT

Σκοπος

Βοήθεια με μορφοποίηση και τεκμηρίωση
Debugging σφαλμάτων κώδικα
