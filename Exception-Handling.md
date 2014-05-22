A threaded application can react on a thrown FailFastException as follows.


[ReactiveThread.java - a thread implementation](https://github.com/KeldOelykke/FailFast/blob/master/Java/Examples/src/starkcoder/failfast/examples/exceptionhandling/multithreaded/ReactiveThread.java)

	/**
	 * Reactive thread that terminates itself if a fail-fast exception occurs.
	 * 
	 * @author Keld Oelykke
	 */
	public class ReactiveThread extends Thread
	{
	
		@Override
		public void run()
		{
			super.run();
	
			// thread start code goes here
	
			{ // thread controller code goes here
				boolean shutdown = false;
				while(!shutdown)
				{
					// do processing
					{ 
						//one method on the thread call-stack may fail-fast
						// and it could catch and discard a fail-fast exception
						try
						{
							String someReference = null;
							if(SFailFast.getChecker().isObjectNull(this, someReference))
							{
								SFailFast.getFailer().failObjectNull(this, "someReference");
							}
						}
						catch(Exception exception)
						{
							// evil - discards all exceptions because developer 'knows' what happens here
						}
					}
					
					{ // reactive code that detects if a fail-fast exception has occurred
						IFailFastException failFastExceptionOrNull = SFailFast.getFailer().getFailFastExceptionOrNull();
						if(null != failFastExceptionOrNull)
						{
							shutdown = true;
						}
					}
				}
			}
			
			// thread exit code goes here
		}
	
	}


[MainExceptionHandlerThreadedTest.java - a main thread simulation](https://github.com/KeldOelykke/FailFast/blob/master/Java/Examples/src/starkcoder/failfast/examples/exceptionhandling/multithreaded/MainExceptionHandlerThreadedTest.java)

		int noOfThreads = 5;
		ReactiveThread[] threads = new ReactiveThread[noOfThreads];
		
		{ // main - this would be in you application startup section
			ICallContractor callContractor = new CallContractor();
			IFailFast failFastOrNull = new FailFast(new Checker(callContractor), new Failer(callContractor), callContractor);
			SFailFast.setFailFastOrNull(failFastOrNull);
			for(int i= 0; i < noOfThreads; ++i)
			{
				threads[i] = new ReactiveThread();
			}
		}
		
		{ // main - this would be your main controller code e.g. event processor
			for(int i= 0; i < noOfThreads; ++i)
			{
				threads[i].start();
			}

			boolean shutdown = false;
			while(!shutdown)
			{
				try
				{
					// add processing calls here
					
					{ // reactive code that detects if a fail-fast exception has occurred
						IFailFastException failFastExceptionOrNull = SFailFast.getFailer().getFailFastExceptionOrNull();
						if(null != failFastExceptionOrNull)
						{
							// add logging to warn that a fail-fast exception has been thrown away
							// Nest the fail-fast exception into a new fail-fast exception to end the application
							throw new FailFastException("Looks like a class intercepted a fail-fast exception.", (Exception)failFastExceptionOrNull);
						}
					}
					
				}
	//				catch to continue looping for a know non-fatal exception, if needed
	//				catch(SomeNonFatalException someNonFatalException)
	//				{
	//					// a non-fatal exception is ignored - logging goes here
	//					// shutdown is false => main-loop continues
	//				}
				catch(FailFastException failFastException)
				{
					// developer error - logging goes here 
					shutdown = true;
				}
				catch(Exception exception)
				{
					// unexpected error - logging goes here 
					shutdown = true;
				}
			}
		}
		
		{ // wait for threads
			for(int i= 0; i < noOfThreads; ++i)
			{
				try
				{
					threads[i].join();
				}
				catch (InterruptedException e)
				{
					// logging goes here 
					// maybe do something about it?
				}
			}
		}
		
		{ // this would be in you application shutdown section
			SFailFast.setFailFastOrNull(null);
		}