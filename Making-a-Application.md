### Adding New Applications

1. **Create Application Component**
   ```typescript
   // client/src/components/apps/MyApp.tsx
   export const MyApp: FC = () => {
     return (
       <div className="p-4">
         <h1>My Custom Application</h1>
         {/* Your app content */}
       </div>
     );
   };
   ```

2. **Register in Desktop**
   ```typescript
   // Add to getDefaultDesktopApps in Desktop.tsx
   { 
     id: 'my-app', 
     name: 'My App', 
     icon: 'app-icon', 
     description: 'My custom application' 
   }
   ```

3. **Add to App Launcher**
   ```typescript
   // Update AppLauncher.tsx to handle the new app
   case 'my-app':
     return <MyApp />;
   ```