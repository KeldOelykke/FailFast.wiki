[ShortNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotDefaultFailNoMessage() {
		short valueA = 1;
		try
		{
			if(checker.isShortNotDefault(this, valueA))
			{
				failer.failShortNotDefault(this, "valueA");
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
	public void testObjectNotDefaultFailMessage() {
		short valueA = 1;
		try
		{
			if(checker.isShortNotDefault(this, valueA))
			{
				failer.failShortNotDefault(this, "valueA", "Extra info goes here");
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
	public void testObjectNullFail() {
		Short referenceA = null;
		try
		{
			if(checker.isShortNotDefault(this, referenceA))
			{
				failer.failShortNotDefault(this, "referenceA");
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
	public void testObjectDefaultNoFail() {
		short valueA = 0;
		if(checker.isShortNotDefault(this, valueA))
		{
			failer.failShortNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testObjectDefaultChangedNoFail() {
		short valueA = 1;
		checker.setShortDefault(valueA);
		if(checker.isShortNotDefault(this, valueA))
		{
			failer.failShortNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortNotDefaultTest.testObjectNotDefaultFailNoMessage: Short 'valueA'(1) is NOT default(0).*

*ShortNotDefaultTest.testObjectNotDefaultFailMessage: Short 'valueA'(1) is NOT default(0). Extra info goes here.*

*ShortNotDefaultTest.testObjectNullFail: Short 'referenceA'(null) is NOT default(0).*