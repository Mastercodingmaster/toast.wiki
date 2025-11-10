# Welcome to the toast wiki!

Usage of the Toast Package

***
## Basic Usage
```typescript
toast({
  position: "bottom-right",
  title: "Welcome to Toast!"
  description: "This is an example of how to use toast"
  variant: "information"
})
```
**Note that the default variant (if you don't put a variant selector) is the success variant**

## Examples

### Showing a success message when a user clicks a button
```typescript
function showToast() {
  toast({
    title: "Success"
    description: "Your form has been turned in!"
  })
  return (
    <div className="button">
      <Button onClick={showToast()}>Submit Form</Button>
    </div>
}
```

### **More Examples soon**