[ShortDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectDefaultFailNoMessage() {
		short valueA = 0;
		try
		{
			if(checker.isShortDefault(this, valueA))
			{
				failer.failShortDefault(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectDefaultFailMessage() {
		short valueA = 0;
		try
		{
			if(checker.isShortDefault(this, valueA))
			{
				failer.failShortDefault(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectNullNoFail() {
		Short referenceA = null;
		if(checker.isShortDefault(this, referenceA))
		{
			failer.failShortDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test
	public void testObjectNotDefaultNoFail() {
		short valueA = 1;
		if(checker.isShortDefault(this, valueA))
		{
			failer.failShortDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectChangedDefaultFail() {
		short valueA = 1;
		checker.setShortDefault(valueA);
		try
		{
			if(checker.isShortDefault(this, valueA))
			{
				failer.failShortDefault(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*ShortDefaultTest.testObjectChangedDefaultFail: Short 'valueA'(1) is default(1).*

*ShortDefaultTest.testObjectDefaultFailMessage: Short 'valueA'(0) is default(0). Extra info goes here.*

*ShortDefaultTest.testObjectDefaultFailNoMessage: Short 'valueA'(0) is default(0).*