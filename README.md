package main

import (
	"encoding/csv"
	"encoding/json"
	"flag"
	"fmt"
	"os"
	"path"
	"strconv"
	"time"
)

type Expense struct {
	ID       int       `json:"id"`
	Date     string    `json:"date"` // YYYY-MM-DD
	Category string    `json:"category"`
	Amount   float64   `json:"amount"`
	Note     string    `json:"note"`
}

const storeFile = "expenses.json"

func load() ([]Expense, error) {
	if _, err := os.Stat(storeFile); os.IsNotExist(err) {
		return []Expense{}, nil
	}
	b, err := os.ReadFile(storeFile)
	if err != nil {
		return nil, err
	}
	var ex []Expense
	if err := json.Unmarshal(b, &ex); err != nil {
		return nil, err
	}
	return ex, nil
}

func save(ex []Expense) error {
	b, _ := json.MarshalIndent(ex, "", "  ")
	return os.WriteFile(storeFile, b, 0644)
}

func nextID(ex []Expense) int {
	max := 0
	for _, e := range ex {
		if e.ID > max { max = e.ID }
	}
	return max + 1
}

func monthKey(dateStr string) string {
	t, _ := time.Parse("2006-01-02", dateStr)
	return fmt.Sprintf("%04d-%02d", t.Year(), int(t.Month()))
}

func main() {
	addDate := flag.String("date", "", "date YYYY-MM-DD (default today)")
	addCat := flag.String("cat", "", "category")
	addAmt := flag.Float64("amt", 0, "amount e.g. 12.50")
	addNote := flag.String("note", "", "note")
	list := flag.Bool("list", false, "list expenses")
	report := flag.Bool("report", false, "monthly report")
	export := flag.String("export", "", "export CSV to path")
	flag.Parse()

	exp, err := load()
	if err != nil {
		fmt.Println("load error:", err); return
	}

	switch {
	case *addCat != "" && *addAmt > 0:
		date := *addDate
		if date == "" { date = time.Now().Format("2006-01-02") }
		e := Expense{
			ID: nextID(exp),
			Date: date,
			Category: *addCat,
			Amount: *addAmt,
			Note: *addNote,
		}
		exp = append(exp, e)
		if err := save(exp); err != nil { fmt.Println("save error:", err); return }
		fmt.Printf("Added: %#v\n", e)
	case *list:
		if len(exp) == 0 { fmt.Println("No expenses yet."); return }
		fmt.Println("Expenses:")
		for _, e := range exp {
			fmt.Printf("%d | %s | %-10s | €%.2f | %s\n", e.ID, e.Date, e.Category, e.Amount, e.Note)
		}
	case *report:
		if len(exp) == 0 { fmt.Println("No expenses yet."); return }
		byMonth := map[string]float64{}
		for _, e := range exp {
			byMonth[monthKey(e.Date)] += e.Amount
		}
		fmt.Println("Monthly totals:")
		for m, s := range byMonth {
			fmt.Printf("%s -> €%.2f\n", m, s)
		}
	case *export != "":
		if len(exp) == 0 { fmt.Println("No expenses to export."); return }
		out := *export
		os.MkdirAll(path.Dir(out), 0755)
		f, err := os.Create(out)
		if err != nil { fmt.Println("create error:", err); return }
		defer f.Close()
		w := csv.NewWriter(f)
		w.Write([]string{"id","date","category","amount","note"})
		for _, e := range exp {
			w.Write([]string{strconv.Itoa(e.ID), e.Date, e.Category, fmt.Sprintf("%.2f", e.Amount), e.Note})
		}
		w.Flush()
		fmt.Println("Exported to", out)
	default:
		fmt.Println("Expense Tracker")
		fmt.Println("Examples:")
		fmt.Println("  -cat=food -amt=12.50 -note=\"lunch\"      add expense")
		fmt.Println("  -list                                     list all")
		fmt.Println("  -report                                   show monthly totals")
		fmt.Println("  -export=out.csv                           export CSV")
	}
}
