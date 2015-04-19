[ShortGreaterOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortGreaterOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		short valueA = 125;
		short valueB = 124;
		try
		{
			if(checker.isShortGreaterOrEquals(this, valueA, valueB))
			{
				failer.failShortGreaterOrEquals(this, "valueA", "valueB");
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
	public void testComparableGreaterFailMessage() {
		short valueA = 124;
		short valueB = -124;
		try
		{
			if(checker.isShortGreaterOrEquals(this, valueA, valueB))
			{
				failer.failShortGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableEqualsFailNoMessage() {
		short valueA = -124;
		short valueB = -124;
		try
		{
			if(checker.isShortGreaterOrEquals(this, valueA, valueB))
			{
				failer.failShortGreaterOrEquals(this, "valueA", "valueB");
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
	public void testComparableEqualsFailMessage() {
		short valueA = 125;
		short valueB = 125;
		try
		{
			if(checker.isShortGreaterOrEquals(this, valueA, valueB))
			{
				failer.failShortGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterOrEqualsNoFail() {
		short valueA = 122;
		short valueB = 123;
		if(checker.isShortGreaterOrEquals(this, valueA, valueB))
		{
			failer.failShortGreaterOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortGreaterOrEqualsTest.testComparableEqualsFailNoMessage: Short 'valueA'(-124) is greater than or equal to Short 'valueB'(-124).*

*ShortGreaterOrEqualsTest.testComparableGreaterFailMessage: Short 'valueA'(124) is greater than or equal to Short 'valueB'(-124). Extra info goes here.*

*ShortGreaterOrEqualsTest.testComparableEqualsFailMessage: Short 'valueA'(125) is greater than or equal to Short 'valueB'(125). Extra info goes here.*

*ShortGreaterOrEqualsTest.testComparableGreaterFailNoMessage: Short 'valueA'(125) is greater than or equal to Short 'valueB'(124).*