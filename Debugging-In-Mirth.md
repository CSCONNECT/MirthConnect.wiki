Currently only option is `logger.info(message);`

This guy made an attempt for developer env debugging and debugging on server environment still under development http://www.mirthcorp.com/community/issues/browse/MIRTH-2148

https://www.mirthcorp.com/community/forums/showthread.php?t=7018 


    import com.mirth.connect.server.util.JavaScriptUtil;
    import org.mozilla.javascript.ContextFactory;
    import org.mozilla.javascript.Scriptable;
    import org.mozilla.javascript.tools.debugger.ScopeProvider;
    
    public class Main {
        public static void main(String[] args) {
            //
            // Start Rhino debugger in embedded mode. Pass it the global javascript contextFactory and the global scope object.
            // The script debugger will then attach itself as a debugger and get callbacks for context creation, script compilation
            // complete, etc. After starting everything, redeploy all the channels in Mirth to get them displayed in the debugger!
            //
            org.mozilla.javascript.ContextFactory contextFactory = org.mozilla.javascript.ContextFactory.getGlobal();
            Scriptable scope = JavaScriptUtil.getInstance().getScope();
            org.mozilla.javascript.tools.debugger.Main rhinoDebugger = org.mozilla.javascript.tools.debugger.Main.mainEmbedded(contextFactory, scope, null);
            //
            // Now start Mirth
            //
            com.mirth.connect.server.Mirth.main(args);
        }
    }
